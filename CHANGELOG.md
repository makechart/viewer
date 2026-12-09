# Change Logs

## v0.0.12

 - playground: start with the first sample ( `mod.samples`, idx 0, with its `cfg` ) when the chart has `samples`, as a
   new chart in the editor does; the cases are still in the case menu. charts without `samples` start with the first
   case as before


## v0.0.11

 - playground: list each of `mod.samples(o)` in the data menu ( `sample: <label> ( <name> )` ), loaded with
   `mod.sample({lng, idx})`; charts without `samples` still get one `sample` item. a sample's `cfg` is applied
   over the current config, and the config panel follows. `sample` may return a Promise
 - playground: language menu ( `en`, `zh-TW`, `zh-CN`, or `?lng=` ) passed to `samples` / `sample` as `lng`;
   changing it lists the samples again


## v0.0.10

 - playground: picking a case applies its `block` ( suite and case, the case's first, same as the run ), and the
   chart is created again when the block differs - a map's `state/CA` case used to draw on the chart made from
   `?block=` ( or none ), so its data matched nothing. `?block=<json>` is used when neither gives one. the block
   in use is shown under the chart


## v0.0.9

 - `mctest serve --no-run`: the UI doesn't run the cases when opened ( `/?norun` ), press run to start - opening
   the UI just to go to the playground no longer runs the whole suite first
 - `mctest serve --playground`: open ( and print ) `/playground` instead of the UI
 - playground: the chart fills the available space by default ( `填滿視窗` ); turn it off to use the case's size
   and drag the corner to resize
 - playground: restyle the config panel
   - one collapsible card per top-level section ( top-level items go in `general` ), sub-sections as headings
     inside it, with the section descriptions from `mod.tabinfo`
   - item names from `name` or the key made readable, item descriptions ( `desc` ) under each item ( toggle `說明` )
   - switches for booleans, a number box next to sliders, round color swatches with the value, palettes as color strips
   - new widgets: `quantity` ( number + unit, e.g. font size ) and `font` ( font name )


## v0.0.8

 - every case ( except dash ) checks the chart's `mod.tabinfo` ( section descriptions, @plotdb/chart >= 3.17.0 ):
   a key matching no section in `mod.config` makes the case an `error`, listing the keys. sections are decided by
   konfig's own rule ( `konfig.tab.check` ), so the test page now loads `@plotdb/konfig`
   - konfig without `konfig.tab` ( < 4.12.0 ) only warns and skips. after upgrading viewer, run `npm update` so the
     chart repo's konfig ( pulled in by @plotdb/chart ) is upgraded too - `node_modules` of the chart repo is
     searched before viewer's own
 - upgrade `@plotdb/konfig` to `^4.12.0` and `@plotdb/chart` to `^3.17.0`


## v0.0.7

 - dash cases load `@plotdb/dash` from `index.min.js` / `index.min.css` instead of `web/static/js/dash.js` /
   `web/static/css/dash.css`. dash now builds into `dist/` ( flattened to the package root on publish ), and
   `web/static/` is not versioned or published - a linked repo only worked because its dev server had built
   `web/static/js/dash.js` locally, and the published package would not have loaded at all. a linked dir
   still resolves `dist/` first


## v0.0.6

 - dash cases load the panel block from `@plotdb/dash`'s `block/panel/index.html` ( versioned in the package )
   instead of `web/static/initiative/1st/...`, a generated demo path that has been renamed
 - add `timeout` ( case or suite, default 30000ms ): a case that takes longer is an `error` naming the stage
   it stopped at ( `load`, `render` or `step n` ), instead of hanging the whole run
 - `settle` also resolves by a timer after `limit`, in case `requestAnimationFrame` stops firing


## v0.0.5

 - `block`: the chart's block data ( e.g. a map's `{level: 'town'}` ), on the suite or on a case ( the case
   wins ). charts that take block data could only be tested with an empty one
 - playground: `?block=<json>` for the same


## v0.0.4

 - upgrade `@makechart/base` to `^0.2.0` ( `lite/index.html` / `d3/index.html` ) and `@plotdb/chart` to
   `^3.7.0` ( `chart.utils` ), so charts extending them can be tested without linking local packages


## v0.0.3

 - ignore empty `style=""` attributes when serializing and comparing: whether one is left depends on
   how a style was set before ( e.g. `style.x = ''` ), not on what is drawn. existing baselines that
   still contain it compare equal without updating


## v0.0.2

 - add playground ( `/playground` in `mctest serve` ): apply any test case's data / config / size,
   replay its steps in real time, swap data from `mod.sample` or suite data, edit raw as CSV and
   binding as JSON, and tweak config from a panel generated from `mod.config`
 - modules not found locally are fetched from npm CDN ( jsdelivr ) and cached in `~/.cache/mctest`.
   add `--offline` to disable it
 - add `ctx.capture(label)`: save the current markup without waiting or flushing, for animation
   frames driven by `chart.anim.step`. `steps` / `cases` accept a single item without an array
 - drag helper sends both pointer and mouse events with integer coordinates ( d3-brush listens to mouse )
 - normalize csscope scope tokens, hex colors as `rgb()` and transform spacing, so d3 / lite
   variants of the same chart compare equal

## v0.0.1

 - init release
 - `mctest` cli: run test cases of a makechart chart in a headless browser and compare the output with
   snapshots in `test/snapshot` ( `-u` to update, `-g` to filter, `--ci`, `--loose`, `--dpr` )
 - `mctest serve`: UI showing current and baseline side by side; accept re-runs the case headlessly
   so snapshots always come from the same environment
 - resolve frontend dependencies at runtime under `/assets/lib/<name>/<ver>/<path>`, with local
   overrides via `-l name:dir` ( same syntax as `fedep -l` ) or `MCTEST_LINK`
 - test case API ( `mctest.suite` ): data sets, per-case config, steps with intermediate snaps,
   pointer drag helper, `combo` / `label` / seeded `random` helpers
 - crossfilter cases via `@plotdb/dash` boards
 - deterministic output: `chart.anim` is switched to manual and flushed, capture waits for a quiet DOM,
   markup is serialized with sorted attributes and rounded numbers, volatile ids are normalized
