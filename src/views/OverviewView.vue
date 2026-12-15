<script setup>
import { computed, ref, watch } from 'vue'
import { ARMORS, classVar } from '../data/meta.js'
import { METRIC, changeOf, changedCell, display, extent, isAbility, isApprox, prevDisplay, value, weaponById, weapons } from '../data/metrics.js'
import { store, toggleCompare, MAX_COMPARE } from '../store.js'
import { ammoName, clsName, fullName, metricName, nameOf, t } from '../i18n/index.js'
import ChangeBadge from '../components/ChangeBadge.vue'
import ClassFilter from '../components/ClassFilter.vue'
import Seg from '../components/Seg.vue'
import WeaponDrawer from '../components/WeaponDrawer.vue'

const PRESETS = {
  combat: ['chest', 'rpm', 'bullets', 'ttk', 'dps', 'mag'],
  tolerance: ['ttk', 'mag', 'magDmg', 'tolerance', 'ttm'],
  handling: ['reloadEmpty', 'reloadTac', 'run', 'hip', 'ads', 'recoil', 'hipAcc', 'handling'],
  timing: ['draw', 'holster', 'sprint', 'adsTime', 'reloadEmpty', 'reloadTac']
}

const classes = ref([])
const query = ref('')
const onlyChanged = ref(false)
// Abilities (ultimates) are reference rows, not weapon picks: hidden unless asked for
const showAbilities = ref(false)
const abilityCount = weapons.filter(isAbility).length
const changedCount = weapons.filter(changeOf).length
const preset = ref('combat')
const sort = ref({ key: 'ttk', dir: 'asc' })

const presetOptions = computed(() =>
  Object.keys(PRESETS).map(k => ({ value: k, label: t(`preset.${k}`) }))
)

const columns = computed(() => PRESETS[preset.value].map(k => METRIC[k]))

// Search text covers both languages, so "R-99" or "冲锋枪" work whatever the UI language
const haystack = new Map(
  weapons.map(w => [w.id, [...w.name.zh, ...w.name.en, w.cls, w.ammo].join(' ').toLowerCase()])
)

const rows = computed(() => {
  const q = query.value.trim().toLowerCase()
  const list = weapons.filter(w => {
    if (classes.value.length && !classes.value.includes(w.cls)) return false
    if (onlyChanged.value && !changeOf(w)) return false
    if (!showAbilities.value && isAbility(w)) return false
    if (!q) return true
    return haystack.get(w.id).includes(q) || `${clsName(w.cls)} ${ammoName(w.ammo)}`.toLowerCase().includes(q)
  })
  const { key, dir } = sort.value
  const m = METRIC[key]
  const mul = dir === 'asc' ? 1 : -1
  return [...list].sort((a, b) => {
    if (m) {
      const va = value(a, m, store.armor)
      const vb = value(b, m, store.armor)
      if (va == null) return vb == null ? a.id - b.id : 1
      if (vb == null) return -1
      return (va - vb) * mul || a.id - b.id
    }
    if (key === 'name') return fullName(a).localeCompare(fullName(b), store.lang) * mul
    if (key === 'cls') return a.cls.localeCompare(b.cls, 'zh') * mul || a.id - b.id
    return (a.id - b.id) * mul
  })
})

// Bar scales for the visible columns and for the sort metric (phones show only the sort metric)
const ranges = computed(() => {
  const list = [...columns.value]
  if (METRIC[sort.value.key] && !list.includes(METRIC[sort.value.key])) list.push(METRIC[sort.value.key])
  return Object.fromEntries(list.map(m => [m.key, extent(m, store.armor)]))
})

const barWidth = (w, m) => {
  const v = value(w, m, store.armor)
  if (v == null) return 0
  const [, hi] = ranges.value[m.key]
  return hi > 0 ? (v / hi) * 100 : 0
}

const sortBy = key => {
  const m = METRIC[key]
  const best = m ? (m.dir === 'low' ? 'asc' : 'desc') : 'asc'
  sort.value = sort.value.key === key
    ? { key, dir: sort.value.dir === 'asc' ? 'desc' : 'asc' }
    : { key, dir: best }
}

// Switching column group: keep the sort if its column is still shown, otherwise sort by the
// group's first column (the phone sort menu only lists the group's columns)
watch(preset, () => {
  const key = sort.value.key
  if (METRIC[key] && !PRESETS[preset.value].includes(key)) sortBy(PRESETS[preset.value][0])
})

watch(() => store.mobile, mobile => {
  if (mobile && !METRIC[sort.value.key]) sortBy(PRESETS[preset.value][0])
})

const ariaSort = key => (sort.value.key === key ? (sort.value.dir === 'asc' ? 'ascending' : 'descending') : 'none')

// Leaders of the current selection, shown as tiles above the table
// Equal-width bins run from low to high regardless of the sort direction.
const distribution = ranked => {
  if (ranked.length < 2) return []
  const lo = Math.min(ranked[0].v, ranked.at(-1).v)
  const range = Math.abs(ranked[0].v - ranked.at(-1).v)
  if (!range) return []
  const bins = Array(18).fill(0)
  for (const { v } of ranked) bins[Math.min(bins.length - 1, Math.floor((v - lo) / range * bins.length))]++
  const peak = Math.max(...bins)
  return bins.map(n => n / peak)
}

const LEADERS = ['ttk', 'dps', 'ttm', 'reloadEmpty']
const leaders = computed(() =>
  LEADERS.map(key => {
    const m = METRIC[key]
    const ranked = rows.value
      .map(w => ({ w, v: value(w, m, store.armor) }))
      // abilities are not weapon picks, and ranged values are not a definite lead
      .filter(x => x.v != null && !isAbility(x.w) && !isApprox(x.w, m, store.armor))
      .sort((a, b) => (m.dir === 'low' ? a.v - b.v : b.v - a.v))
    const [first, second] = ranked
    return {
      key,
      label: t(`ov.lead.${key}`),
      m,
      w: first?.w,
      bins: distribution(ranked),
      text: first ? display(first.w, m, store.armor) : '—',
      gap: first && second ? Math.abs(first.v - second.v) : null,
      second: second?.w
    }
  })
)

const gapText = l => {
  if (l.gap == null) return ''
  // a gap that rounds to zero at display precision reads as a tie
  if (Number((l.m.pct ? l.gap * 100 : l.gap).toFixed(l.m.dec)) === 0) return t('ov.lead.tie', { n: nameOf(l.second).base })
  const v = l.m.pct ? `${(l.gap * 100).toFixed(0)}%` : `${l.gap.toFixed(l.m.dec)}${l.m.unit}`
  return t('ov.lead.gap', { v })
}

const resetFilters = () => {
  classes.value = []
  query.value = ''
  onlyChanged.value = false
  showAbilities.value = false
}

const selected = computed(() => weaponById.get(store.selected) ?? null)
const select = w => { store.selected = store.selected === w.id ? null : w.id }
const color = w => classVar(w.cls)
// On phones the sorted metric is shown next to each name instead of a wide table
const sortMetric = computed(() => METRIC[sort.value.key] ?? METRIC.ttk)
const inCompare = w => store.compare.includes(w.id)
const compareFull = computed(() => store.compare.length >= MAX_COMPARE)

const armorColor = computed(() => `var(${ARMORS.find(a => a.key === store.armor).color})`)
</script>

<template>
  <section class="view">
    <div class="toolbar">
      <ClassFilter v-model="classes" :show-abilities="showAbilities" />
      <button class="chip chg-chip" :aria-pressed="onlyChanged" @click="onlyChanged = !onlyChanged">
        <i class="dot"></i>{{ t('chg.filter') }} <small>{{ changedCount }}</small>
      </button>
      <button class="chip" :aria-pressed="showAbilities" @click="showAbilities = !showAbilities">
        {{ t('ov.abilities') }} <small>{{ abilityCount }}</small>
      </button>
      <label class="search">
        <svg class="icon" viewBox="0 0 24 24" aria-hidden="true"><circle cx="10.5" cy="10.5" r="6.8"/><path d="m16 16 5 5"/></svg>
        <input v-model="query" class="field" type="search" :aria-label="t('ov.search')" :placeholder="t('ov.search')">
      </label>
    </div>

    <div class="leaders">
      <button
        v-for="l in leaders"
        :key="l.key"
        class="card lead"
        :data-metric="l.key"
        :aria-pressed="!!l.w && store.selected === l.w.id"
        :class="{ on: l.w && store.selected === l.w.id }"
        :style="l.w ? { '--dot': color(l.w) } : null"
        :disabled="!l.w"
        @click="l.w && select(l.w)"
      >
        <span class="lead-label">
          <svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
            <template v-if="l.key === 'ttk'"><circle cx="12" cy="14" r="8"/><path d="M9 2h6m-3 0v4m0 8 3-4m3-3 2-2"/></template>
            <path v-else-if="l.key === 'dps'" d="m14 2-10 12h7l-1 8 10-12h-7z"/>
            <path v-else-if="l.key === 'ttm'" d="m12 2 8 3v6q0 7-8 11-8-4-8-11V5zM8 12l3 3 5-6"/>
            <path v-else d="M3 11a9 9 0 1 1 2 7m-2-7V5m0 6h6m3-4v6l4 2"/>
          </svg>
          {{ l.label }}
          <i v-if="l.m.armor" class="dot armor-dot" :style="{ '--dot': armorColor }"></i>
        </span>
        <strong class="num"><span :key="l.text">{{ l.text }}</span><small v-if="l.w">{{ l.m.unit }}</small></strong>
        <span v-if="l.bins.length" class="distribution" :title="t('ov.distribution')" aria-hidden="true">
          <i v-for="(n, i) in l.bins" :key="i" :class="{ best: i === (l.m.dir === 'low' ? 0 : l.bins.length - 1) }"
             :style="{ transform: 'scaleY(' + n + ')' }"></i>
        </span>
        <span v-if="l.w" class="lead-name"><i class="dot"></i><b>{{ nameOf(l.w).base }}</b><em v-if="nameOf(l.w).state">{{ nameOf(l.w).state }}</em></span>
        <span class="lead-gap muted">{{ gapText(l) }}</span>
      </button>
    </div>

    <div class="body" :class="{ withDrawer: selected && !store.sheet }">
      <div class="card results">
        <div class="table-tools">
          <h2><svg class="icon" viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="4" width="18" height="16" rx="2"/><path d="M3 10h18M9 10v10M3 15h18"/></svg>{{ t('ov.table') }}</h2>
          <span class="muted count" aria-live="polite">{{ t('ov.count', { n: rows.length }) }}</span>
          <Seg v-model="preset" :options="presetOptions" />
        </div>
        <div v-if="store.mobile" class="mlist-card">
          <div class="msort">
            <span class="label">{{ t('ov.sortBy') }}</span>
            <select :aria-label="t('ov.sortBy')" :value="sortMetric.key" class="field" @change="sortBy($event.target.value)">
              <option v-for="m in columns" :key="m.key" :value="m.key">{{ metricName(m) }}</option>
            </select>
            <button class="icon-btn" :aria-label="t('ov.reverse')" @click="sortBy(sortMetric.key)">
              <svg class="icon" viewBox="0 0 24 24" :style="{ transform: sort.dir === 'asc' ? 'none' : 'rotate(180deg)' }"><path d="M12 20V4m-6 6 6-6 6 6"/></svg>
            </button>
          </div>
          <ul class="mlist">
            <li
              v-for="(w, i) in rows"
              :key="w.id"
              :class="{ active: store.selected === w.id }"
              :style="{ '--dot': color(w) }"
              role="button"
              tabindex="0"
              @keydown.enter="select(w)"
              @keydown.space.prevent="select(w)"
              @click="select(w)"
            >
              <span class="m-idx muted num">{{ i + 1 }}</span>
              <i class="dot"></i>
              <span class="m-name">
                <b>{{ nameOf(w).base }} <ChangeBadge :type="changeOf(w)" class="m-badge" /></b>
                <small>{{ [nameOf(w).state, clsName(w.cls)].filter(Boolean).join(' · ') }}</small>
              </span>
              <span class="m-val num">
                <span class="bar" :style="{ '--w': `${barWidth(w, sortMetric)}%` }"></span>
                <b>{{ display(w, sortMetric, store.armor, { unit: true }) }}</b>
              </span>
            </li>
          </ul>
        </div>

        <div v-else class="scroll">
          <table>
            <thead>
              <tr>
                <th class="c-pick"></th>
                <th class="c-idx">#</th>
                <th class="c-name" :aria-sort="ariaSort('name')" @click="sortBy('name')">
                  <button class="sort">{{ t('col.weapon') }}<i class="arrow"></i></button>
                </th>
                <th class="c-cls" :aria-sort="ariaSort('cls')" @click="sortBy('cls')">
                  <button class="sort">{{ t('col.class') }}<i class="arrow"></i></button>
                </th>
                <th class="c-ammo">{{ t('col.ammo') }}</th>
                <th
                  v-for="m in columns"
                  :key="m.key"
                  class="c-num"
                  :title="t(`ex.better.${m.dir}`)"
                  :aria-sort="ariaSort(m.key)"
                  @click="sortBy(m.key)"
                >
                  <button class="sort"><i v-if="m.armor" class="dot armor-dot" :style="{ '--dot': armorColor }"></i>{{ metricName(m) }}<i class="arrow"></i></button>
                </th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="(w, i) in rows"
                :key="w.id"
                :class="{ active: store.selected === w.id }"
                :style="{ '--dot': color(w) }"
                @click="select(w)"
              >
                <td class="c-pick">
                  <button
                    class="pick"
                    :class="{ on: inCompare(w) }"
                    :disabled="!inCompare(w) && compareFull"
                    :aria-pressed="inCompare(w)"
                    :aria-label="t(inCompare(w) ? 'dr.remove' : 'dr.add') + ' · ' + fullName(w)"
                    @click.stop="toggleCompare(w.id)"
                  >
                    <svg viewBox="0 0 24 24"><path v-if="inCompare(w)" d="m5 12.5 4.5 4.5L19 7.5" /><path v-else d="M12 6v12M6 12h12" /></svg>
                  </button>
                </td>
                <td class="c-idx muted">{{ i + 1 }}</td>
                <td class="c-name">
                  <i class="dot"></i>
                  <button class="open-detail" :title="fullName(w)">{{ nameOf(w).base }}</button>
                  <span v-if="nameOf(w).state" class="muted state">{{ nameOf(w).state }}</span>
                  <ChangeBadge :type="changeOf(w)" />
                </td>
                <td class="c-cls">{{ clsName(w.cls) }}</td>
                <td class="c-ammo"><span class="tag">{{ ammoName(w.ammo) }}</span></td>
                <td v-for="m in columns" :key="m.key" class="c-num" :class="{ sorted: m.key === sort.key }">
                  <span v-if="m.key === sort.key" class="bar" :style="{ '--w': `${barWidth(w, m)}%` }"></span>
                  <span
                    class="val"
                    :class="{ nil: value(w, m, store.armor) == null, chg: changedCell(w, m, store.armor) }"
                    :title="changedCell(w, m, store.armor) ? t('chg.prev', { v: prevDisplay(w, m, store.armor) }) : null"
                  >{{ display(w, m, store.armor) }}</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div v-if="!rows.length" class="no-results">
          {{ t('ov.empty') }}
          <button class="btn" @click="resetFilters">{{ t('ov.reset') }}</button>
        </div>
      </div>

      <Transition name="detail">
        <WeaponDrawer v-if="selected" :weapon="selected" :sheet="store.sheet" @close="store.selected = null" />
      </Transition>
    </div>
  </section>
</template>

<style scoped>
.chg-chip {
  --dot: var(--chg-buff);
}

.chg-chip .dot {
  background: linear-gradient(90deg, var(--chg-buff) 50%, var(--chg-nerf) 50%);
}

.val.chg {
  text-decoration: underline dotted color-mix(in srgb, var(--text-3) 70%, transparent);
  text-underline-offset: 3px;
  cursor: help;
}

.toolbar { gap: 8px; }

.search {
  position: relative;
  margin-left: auto;
  width: clamp(180px, 18vw, 320px);
}

.search svg {
  position: absolute;
  left: 10px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-3);
}

.search input {
  width: 100%;
  padding-left: 34px;
  font-size: 13px;
}

.leaders {
  display: grid;
  flex-shrink: 0;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: var(--space);
}

.lead {
  --tone: var(--accent);
  position: relative;
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  grid-template-areas: 'label label' 'value value' 'name gap';
  align-items: center;
  gap: 4px 8px;
  padding: 14px 17px;
  color: var(--text);
  text-align: left;
  transition: box-shadow 180ms ease, transform 180ms var(--ease);
}

.lead[data-metric='dps'] { --tone: var(--c-ar); }
.lead[data-metric='ttm'] { --tone: var(--c-marksman); }
.lead[data-metric='reloadEmpty'] { --tone: var(--c-lmg); }

@media (hover: hover) {
  .lead:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: var(--shadow), 0 5px 14px -7px color-mix(in srgb, var(--tone) 32%, transparent);
  }
}

.lead.on {
  box-shadow: var(--shadow), inset 0 0 0 1.5px var(--tone);
}

.lead:disabled { cursor: default; }

.lead-label {
  grid-area: label;
  display: flex;
  align-items: center;
  gap: 7px;
  color: var(--text-2);
  font-weight: 550;
  font-size: 13px;
}

.lead-label svg { color: var(--tone); }

.lead strong {
  grid-area: value;
  font-size: clamp(27px, 2vw, 34px);
  font-weight: 680;
  letter-spacing: -.035em;
  line-height: 1.25;
}

.lead strong span {
  display: inline-block;
  animation: reveal 180ms var(--ease);
}

.lead strong small {
  margin-left: 3px;
  font-size: .62em;
  font-weight: 500;
  color: var(--text-3);
}

.distribution {
  position: absolute;
  display: flex;
  gap: 2px;
  right: 17px;
  width: 32%;
  height: 34%;
  top: 32%;
  border-bottom: 1px solid color-mix(in srgb, var(--tone) 18%, transparent);
}

.distribution i {
  flex: 1;
  background: var(--tone);
  border-radius: 2px 2px 0 0;
  transform-origin: bottom;
  opacity: .32;
  transition: transform 260ms var(--ease);
}

.distribution i.best { opacity: 1; }

.lead-name {
  grid-area: name;
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
  overflow: hidden;
  white-space: nowrap;
}

.lead-name b {
  overflow: hidden;
  text-overflow: ellipsis;
  flex-shrink: 0;
  max-width: 100%;
  font-weight: 600;
}

.lead-name em {
  overflow: hidden;
  color: var(--text-3);
  font-size: 12px;
  font-style: normal;
  text-overflow: ellipsis;
}

.lead-gap {
  grid-area: gap;
  font-size: 11.5px;
  white-space: nowrap;
}

.table-tools {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 16px;
  border-bottom: 1px solid var(--line);
}

.table-tools h2 {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0;
  font-size: 15px;
  font-weight: 650;
}

.table-tools svg { color: var(--accent); }
.table-tools .seg { margin-left: auto; }
.count { font-size: 12px; }

.no-results {
  display: grid;
  justify-items: center;
  align-content: center;
  gap: 12px;
  padding: 24px;
  flex: 1;
  color: var(--text-3);
}

.scroll:has(tbody:empty) { flex: none; }

.sort, .open-detail {
  padding: 0;
  border: 0;
  background: none;
  font-weight: inherit;
}

.open-detail { font-weight: 600; }

.body {
  position: relative;
  display: grid;
  flex: 1;
  grid-template-columns: minmax(0, 1fr);
  gap: var(--space);
  min-height: 0;
}

.body.withDrawer {
  grid-template-columns: minmax(0, 1fr) 340px;
}

.results {
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.scroll {
  flex: 1;
  overflow: auto;
}

table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
}

thead th {
  position: sticky;
  top: 0;
  z-index: 2;
  height: 38px;
  padding: 0 10px;
  border-bottom: 1px solid var(--line);
  background: var(--panel-2);
  color: var(--text-2);
  font-size: 12px;
  font-weight: 600;
  text-align: left;
  white-space: nowrap;
  user-select: none;
}

thead th[aria-sort] { cursor: pointer; }

thead th[aria-sort]:hover {
  color: var(--text);
}

thead th[aria-sort='ascending'],
thead th[aria-sort='descending'] {
  background: var(--tint);
  color: var(--accent);
}

.armor-dot {
  width: 6px;
  height: 6px;
  margin-right: 5px;
  vertical-align: 1px;
}

.arrow {
  display: inline-block;
  width: 10px;
  margin-left: 3px;
  font-style: normal;
}

th[aria-sort='ascending'] .arrow::before {
  content: '↑';
}

th[aria-sort='descending'] .arrow::before {
  content: '↓';
}

tbody td {
  height: clamp(34px, 4.25vh, 42px);
  transition: background-color 110ms ease;
  padding: 0 10px;
  border-bottom: 1px solid var(--grid);
  white-space: nowrap;
}

tbody tr {
  cursor: pointer;
}

tbody tr:hover td {
  background: var(--hover);
}

tbody tr.active td {
  background: color-mix(in srgb, var(--dot) 9%, transparent);
}

tbody tr.active td:nth-child(2) {
  box-shadow: inset 2px 0 0 var(--dot);
}

.c-pick {
  width: 34px;
  padding-right: 0 !important;
}

.c-idx {
  width: 36px;
  text-align: right;
  font-size: 11.5px;
}

.c-name {
  width: 25%;
  max-width: 0;
  min-width: 190px;
  overflow: hidden;
  text-overflow: ellipsis;
}

.c-cls {
  width: 84px;
}

.c-ammo {
  width: 74px;
}

td.c-name {
  display: table-cell;
}

td.c-name .dot {
  margin-right: 8px;
  vertical-align: 0;
}

td.c-name .state {
  margin-left: 7px;
  font-size: 12px;
}

td.c-name .chg-badge {
  margin-left: 7px;
}

.c-cls {
  color: var(--text-2);
}

.pick {
  display: grid;
  place-items: center;
  width: 20px;
  height: 20px;
  padding: 0;
  border: 1px solid var(--line-2);
  border-radius: 6px;
  background: transparent;
  color: var(--text-3);
  opacity: .55;
  transition: opacity 120ms ease, color 120ms ease, background-color 120ms ease;
}

tr:hover .pick,
.pick:focus-visible,
.pick.on,
tr.active .pick {
  opacity: 1;
}

.pick svg {
  width: 12px;
  height: 12px;
  fill: none;
  stroke: currentColor;
  stroke-width: 2.2;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.pick:hover:not(:disabled) {
  border-color: var(--primary);
  color: var(--primary);
}

.pick.on {
  border-color: var(--primary);
  background: var(--primary);
  color: var(--on-primary);
}

.pick:disabled {
  cursor: not-allowed;
  opacity: 0.25 !important;
}

/* keep th sticky: only body cells are positioned (for the in-cell bar) */
th.c-num,
td.c-num {
  width: 96px;
  min-width: 86px;
  text-align: right;
}

td.c-num {
  position: relative;
}

.bar {
  position: absolute;
  top: 6px;
  right: 6px;
  bottom: 6px;
  left: 6px;
  border-radius: 4px;
  background: color-mix(in srgb, var(--dot) 18%, transparent);
  transform: scaleX(var(--w));
  transform-origin: left;
  transition: transform 200ms var(--ease);
  pointer-events: none;
}

.val {
  position: relative;
}

td.sorted .val {
  font-weight: 650;
}

.val.nil {
  color: var(--text-3);
}

@media (max-height: 780px) {
  .lead { padding: 10px 14px; gap: 2px 6px; }
  .lead strong { font-size: 25px; }
  .table-tools { padding: 7px 14px; }
}

@media (min-width: 761px) and (max-width: 1199px) {
  .toolbar .class-filter { flex-basis: 100%; }
  .search { width: 230px; }
}

@media (min-width: 1200px) and (max-width: 1380px) {
  .toolbar :deep(.chip) { padding-inline: 8px; }
  .search { flex: 1 1 175px; max-width: 220px; }
}

@media (max-width: 1500px) {
  :lang(en) .lead-gap { display: none; }
}

@media (max-width: 1200px) {
  .lead-gap { display: none; }
}

@media (max-width: 900px), (max-height: 560px) {
  .leaders { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .body.withDrawer { grid-template-columns: minmax(0, 1fr); }
  .results { max-height: 70vh; }
}

.mlist-card {
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.msort {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 12px;
  border-bottom: 1px solid var(--line);
}

.msort select { margin-left: auto; }
.msort svg { transition: transform 180ms var(--ease); }

.mlist {
  margin: 0;
  padding: 0;
  list-style: none;
}

.mlist li {
  display: grid;
  grid-template-columns: 22px 8px minmax(0, 1fr) auto;
  align-items: center;
  gap: 8px;
  min-height: 52px;
  padding: 6px 12px;
  border-bottom: 1px solid var(--grid);
}

.mlist li.active {
  background: color-mix(in srgb, var(--dot) 10%, transparent);
}

.m-idx {
  font-size: 12px;
  text-align: right;
}

.m-name {
  display: grid;
  min-width: 0;
  line-height: 1.3;
}

.m-name b,
.m-name small {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.m-name b {
  font-weight: 600;
}

.m-name small {
  color: var(--text-3);
  font-size: 12px;
}

.m-val {
  position: relative;
  min-width: 84px;
  padding: 4px 8px;
  text-align: right;
}

.m-val .bar {
  inset: 2px 0;
}

.m-val b {
  position: relative;
  font-weight: 650;
}

@media (max-width: 760px) {
  .results { max-height: none; }
  .table-tools { padding: 9px; }
  .table-tools h2, .table-tools .count { display: none; }
  .table-tools .seg { width: 100%; }
  .table-tools :deep(.seg button) { padding: 0 3px; font-size: 12px; }
  .toolbar { gap: 6px; }
  .toolbar > .chip { padding: 0 8px; font-size: 12px; }
  .search { flex: 1 1 122px; min-width: 0; }
  .lead-label { font-size: 12px; gap: 4px; }
  .lead-label svg { width: 15px; }
  .lead-name { font-size: 12px; }
  .lead-name em { font-size: 11px; }
  .distribution { width: 32%; height: 24%; gap: 1px; right: 10px; top: 38%; }
  .lead strong { font-size: 22px; }
  .lead { padding: 10px 11px; gap: 3px 0; }
  .body { display: block; }
  .msort { padding: 2px 10px 9px; }
  .msort .field { height: 30px; font-size: 13px; }
}

@media (max-width: 380px) {
  .distribution { display: none; }
  .lead-label { font-size: 11px; }
  .lead-name em { display: none; }
  .search { flex-basis: 100%; }
}

/* laptops: make room for the drawer by dropping the least useful columns */
@media (max-width: 1500px) {
  .withDrawer .c-ammo {
    display: none;
  }
}

@media (max-width: 1280px) {
  .withDrawer :is(th, td) { padding-inline: 7px; }
  .withDrawer .c-cls {
    display: none;
  }
}
</style>
