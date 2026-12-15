# Changelog

## [1.1.0](https://github.com/OdynBrouwer/hass.tibber_prices/compare/v1.0.0...v1.1.0) (2026-12-15)


### ⚠ BREAKING CHANGES

* **blueprints:** the older appliance blueprints and the Notify Residents script are no longer shipped and cannot be imported or re-imported; copies already imported keep working, so move their automations to the appliance blueprint of your integration.
* **binary_sensor:** relaxation_active, flat_days_detected and relaxation_incomplete are now always present, so a template that checks whether they are defined always finds them; check their value instead.
* **attributes:** templates, automations and dashboards that read an attribute ending in "_%" must use the "_percent" name.
* **periods:** day_price_min, day_price_max and day_price_span of the best/peak price period sensors now use the display unit like price_mean. With prices shown in base currency (€, kr) they read e.g. 0.10 instead of 10; update automations and templates that compare them.
* **trend:** Current Price Trend, Next Price Trend Change and Next Price Trend Change In now follow the trend line, so their states and change times differ from before. previous_direction can also be "stable". Review automations that use these sensors; for "is now cheaper than the next hours?" use the Price Outlook sensors instead.

### 🎉 What's new

* **binary_sensor:** always show the period relaxation and flat-day attributes ([503737c](https://github.com/OdynBrouwer/hass.tibber_prices/commit/503737c1d931538090e007010befe20c7171bb54))
* **blueprints:** add appliance scheduling blueprints with auto-install ([e75e0ed](https://github.com/OdynBrouwer/hass.tibber_prices/commit/e75e0ed1dc903e8f583f184bca67cf525b3bc193))
* **blueprints:** one appliance blueprint per integration, installed on request ([e1e9369](https://github.com/OdynBrouwer/hass.tibber_prices/commit/e1e93695b78d8fea9de73763a70ee569630d907e))
* **cards:** add energy card with solar, battery and grid over the prices ([d37dbab](https://github.com/OdynBrouwer/hass.tibber_prices/commit/d37dbab2bb40ef478a6cfa5fbc0f6a2f7a6b7eb8))
* **cards:** add price_decimals to the chart card for the prices in its head and on its curve ([#298](https://github.com/OdynBrouwer/hass.tibber_prices/issues/298)) ([87037c1](https://github.com/OdynBrouwer/hass.tibber_prices/commit/87037c17764750d7f1593cca5fe96f1a1c928a57)), closes [#293](https://github.com/OdynBrouwer/hass.tibber_prices/issues/293)
* **cards:** add the chart card and open cards in windows of each other ([0e3856c](https://github.com/OdynBrouwer/hass.tibber_prices/commit/0e3856c27fabeb7c5a8aa8c3757f49fb75313a1c))
* **cards:** add the forecast card, the now card and a tile feature ([a9909bf](https://github.com/OdynBrouwer/hass.tibber_prices/commit/a9909bf9c288666660b1779818cba7b53a52e2dc))
* **cards:** name the time zone of a repeated hour by its abbreviation and mention clock changes in the details ([ecc4454](https://github.com/OdynBrouwer/hass.tibber_prices/commit/ecc445406dd3a8db07c82ebf07c57a8285628251))
* **cards:** offer a reload when an update left a page with old cards ([#281](https://github.com/OdynBrouwer/hass.tibber_prices/issues/281)) ([0f00a56](https://github.com/OdynBrouwer/hass.tibber_prices/commit/0f00a56c1a531e567e6ec215e76c95031409f290))
* **cards:** rank, day-before curve, theme colors and shared cursors ([#392](https://github.com/OdynBrouwer/hass.tibber_prices/issues/392)) ([ed18aae](https://github.com/OdynBrouwer/hass.tibber_prices/commit/ed18aae70f55dff6b0f345d47df11022e7f366de))
* **cards:** read a day's prices by holding a finger on its chart ([c6e6800](https://github.com/OdynBrouwer/hass.tibber_prices/commit/c6e6800abed09766a9eb428918ffe576593b92bd))
* **cards:** show the home's days and add a clock option ([#402](https://github.com/OdynBrouwer/hass.tibber_prices/issues/402)) ([2eb7629](https://github.com/OdynBrouwer/hass.tibber_prices/commit/2eb7629376d8827a2369913e042a39233037f61b))
* **cards:** show the quarter hours of an hour's details unrounded ([e1d855a](https://github.com/OdynBrouwer/hass.tibber_prices/commit/e1d855a0ba9b036427d1420b83b6e442d14e5348))
* **cards:** show the total or the energy price only, per card ([98fe36d](https://github.com/OdynBrouwer/hass.tibber_prices/commit/98fe36d150075f6575fa77636b28d900f1c75a09))
* **coordinator:** log an unreachable Tibber at info instead of error ([be390d2](https://github.com/OdynBrouwer/hass.tibber_prices/commit/be390d2bc4656d6989d370a9330a2641235acf5b))
* **coordinator:** surface prolonged API outages and cache-fallback state ([ada4e33](https://github.com/OdynBrouwer/hass.tibber_prices/commit/ada4e3344894b17ae1a97cb752d9b75599207008))
* deprecate the chart_export block in configuration.yaml in favor of the get_chartdata action ([00a6fd3](https://github.com/OdynBrouwer/hass.tibber_prices/commit/00a6fd30299a9e61bd1d8499ae958d19ec57735f))
* **device:** mark headless views in model_id and offer them in the picker ([cdfab43](https://github.com/OdynBrouwer/hass.tibber_prices/commit/cdfab4387fe19351c7b6a1cbe4e21ecb5a589d5e))
* **docs:** add comprehensive configuration documentation for Tibber Prices integration ([ee9adce](https://github.com/OdynBrouwer/hass.tibber_prices/commit/ee9adce9d52d1da31b789e5e341a64b3b4d97263))
* **docs:** add price phase sensors documentation and update references ([76a3a0f](https://github.com/OdynBrouwer/hass.tibber_prices/commit/76a3a0f1fde28f7991457d20d3a36ae598c0db3c))
* **entity:** expose integration version as sw_version in device info ([2d2873f](https://github.com/OdynBrouwer/hass.tibber_prices/commit/2d2873f75f7971c7bbffaedc799c5a0c1c027516))
* **entity:** show time-travel views as reached through their home device ([#336](https://github.com/OdynBrouwer/hass.tibber_prices/issues/336)) ([d11fa36](https://github.com/OdynBrouwer/hass.tibber_prices/commit/d11fa36b8e17bb9bd350b23280a848771bc55b3a))
* **manifest:** list the integration as a cloud service in Home Assistant ([00a6fd3](https://github.com/OdynBrouwer/hass.tibber_prices/commit/00a6fd30299a9e61bd1d8499ae958d19ec57735f))
* **marketplace:** support the built-in Marketplace, rename to Tibber Prices & Planning ([2d670dd](https://github.com/OdynBrouwer/hass.tibber_prices/commit/2d670dd5177a5bddd37d43d7e4d2eddd513560da))
* **options:** show persistent repair issue after currency mode change ([061b42b](https://github.com/OdynBrouwer/hass.tibber_prices/commit/061b42b8f34715c254a380c5c1d846c0c1b3ffd2))
* **pricing:** add relaxation logic for progressive filter loosening ([303a7c7](https://github.com/OdynBrouwer/hass.tibber_prices/commit/303a7c7835cb2e544017cd19f601cfe2916d8b76))
* **pricing:** enhance scheduling actions with new parameters ([303a7c7](https://github.com/OdynBrouwer/hass.tibber_prices/commit/303a7c7835cb2e544017cd19f601cfe2916d8b76))
* **release:** add Claude Code backend for release notes ([2e1cabc](https://github.com/OdynBrouwer/hass.tibber_prices/commit/2e1cabc34be25f0069c8d7c2cadb528ffd967682))
* **repairs:** make notices confirmable and tidy issues on start ([ef058d3](https://github.com/OdynBrouwer/hass.tibber_prices/commit/ef058d38dbcfa834ee854a6c0e5412ee22a013a2))
* require Home Assistant 2026.12 or newer ([cfb04dc](https://github.com/OdynBrouwer/hass.tibber_prices/commit/cfb04dca2bb78053fd2136a996d1d889156e2cf1))
* **sensors:** add a price outlook to the current price sensor ([3a0ae90](https://github.com/OdynBrouwer/hass.tibber_prices/commit/3a0ae90221aababcb45eceeac089d18fabfc9098))
* **sensors:** add new price phase and duration sensors ([c85f499](https://github.com/OdynBrouwer/hass.tibber_prices/commit/c85f4991abeb32282a5b443e02cc38cf379b06c0))
* **sensors:** expose currency on chart_data_export for attribute-based consumers ([d62938a](https://github.com/OdynBrouwer/hass.tibber_prices/commit/d62938ac14c3847f91024286d3fd87af70adfd9f)), closes [#201](https://github.com/OdynBrouwer/hass.tibber_prices/issues/201)
* **sensors:** show the windows behind hourly sensors and cheap stretches ([ef5deb4](https://github.com/OdynBrouwer/hass.tibber_prices/commit/ef5deb4ecc9aef608cfcd7748c9294803526c072))
* **sensor:** use dynamic precision for price rounding and display ([a4ad506](https://github.com/OdynBrouwer/hass.tibber_prices/commit/a4ad506e01d087efa2ddfc62d515ecbfd5675507))
* **service-actions:** compare block results with starting now ([#388](https://github.com/OdynBrouwer/hass.tibber_prices/issues/388)) ([d5fbef1](https://github.com/OdynBrouwer/hass.tibber_prices/commit/d5fbef1e6322170f011fa5f6a5d7ddd64f8c0838))
* **service-actions:** mark the scheduling actions as stable ([21c50ec](https://github.com/OdynBrouwer/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* **service-actions:** rebuild the ApexCharts generator for ApexCharts Card 3 ([6d882cf](https://github.com/OdynBrouwer/hass.tibber_prices/commit/6d882cfd71d1a2489a91be4254d4b0e41cb07188))
* **services:** add get_dashboard_yaml for a complete dashboard view ([41a5632](https://github.com/OdynBrouwer/hass.tibber_prices/commit/41a56325c20f487ea3635bd46f74984402402d3b))
* **services:** add plan_charging service for battery/EV scheduling ([96f36a3](https://github.com/OdynBrouwer/hass.tibber_prices/commit/96f36a33397ec4ac239f7de4630878ebd69722b4))
* **services:** add power-profile-weighted window selection ([b93eedf](https://github.com/OdynBrouwer/hass.tibber_prices/commit/b93eedf00eb34f93afa862841ec6b08143b34b3b))
* **services:** add price_source parameter to get_chartdata and get_apexcharts_yaml ([dc4933e](https://github.com/OdynBrouwer/hass.tibber_prices/commit/dc4933ec5cb545a58ec784a66ea063e5ec527719))
* **services:** add sequential parameter to find_cheapest_schedule ([31fca73](https://github.com/OdynBrouwer/hass.tibber_prices/commit/31fca73ccd6cfd1e68c364a077123ab1a3f88023))
* **services:** allow entity IDs as service parameter values ([e01cc5d](https://github.com/OdynBrouwer/hass.tibber_prices/commit/e01cc5d4471643247096fe46f4c0f8b4a16ac638))
* **services:** isolate price-fetch failures and add success flag to responses ([feaf748](https://github.com/OdynBrouwer/hass.tibber_prices/commit/feaf748cb65f983579138f1ffa18fc07d5e5d480))
* **services:** let actions answer for a time-travel view ([8bcbe67](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8bcbe672477e50461e4016e6431c41ad0064f8d7))
* **settings:** add local settings for script permissions ([870b716](https://github.com/OdynBrouwer/hass.tibber_prices/commit/870b716681a0c46e918f913cd275da70cd825d42))
* **time-travel:** add yearly mode, headless views and realism controls ([7755cee](https://github.com/OdynBrouwer/hass.tibber_prices/commit/7755cee208cb42ab5d99082ff1f11e1c17079554))
* **time-travel:** enable historical price views as config subentries ([430a858](https://github.com/OdynBrouwer/hass.tibber_prices/commit/430a8587616f2bd6590560c690f3e8829a3f2c13))
* **time-travel:** manage cache lifecycle, warn on retention, document ([a1429cf](https://github.com/OdynBrouwer/hass.tibber_prices/commit/a1429cf3ce43ceb0fc769fec9118918569f61dce))
* **translations:** translate attribute names in the more-info dialog ([3a37c02](https://github.com/OdynBrouwer/hass.tibber_prices/commit/3a37c0242e363090769c414efd9e9864c8048aaf))
* **trend:** make current price trend the direction prices move in now ([fdbc50e](https://github.com/OdynBrouwer/hass.tibber_prices/commit/fdbc50eb5b9c00064e48a242636d350963b47d43))


### 🐛 Fixed

* **api:** accept priceInfoRange-only responses and retry transient empty data ([8da3083](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8da3083fb2422db652ed6a38229d15ddd2da76a3))
* **api:** keep home IDs, names and addresses out of debug logs ([bfee720](https://github.com/OdynBrouwer/hass.tibber_prices/commit/bfee720ac309bc8313b972fe9666e04656182b39))
* **attributes:** leave undeclared attributes out of the recorder, share the half-window threshold ([7cb380f](https://github.com/OdynBrouwer/hass.tibber_prices/commit/7cb380fa67b8f9bab93831a4a179c4a160d2b940))
* **blueprints:** correct remote_start_sensor description in home_connect blueprints ([95d0278](https://github.com/OdynBrouwer/hass.tibber_prices/commit/95d0278241ea54a246fa572781eed71be8cc0707))
* **blueprints:** fix home_connect_alt service call and correct sensor description ([c2ff9cd](https://github.com/OdynBrouwer/hass.tibber_prices/commit/c2ff9cd2f29a44383ad48965349e828648c39488))
* **blueprints:** show the price unit once in appliance notifications ([#389](https://github.com/OdynBrouwer/hass.tibber_prices/issues/389)) ([c78344c](https://github.com/OdynBrouwer/hass.tibber_prices/commit/c78344c5700ba0d7e44ff6deea367c8e291140ce))
* **cards:** fade a pushed-out day name within a few pixels ([e1e344f](https://github.com/OdynBrouwer/hass.tibber_prices/commit/e1e344f181e9649f216b57ddf660f77f5333c641))
* **cards:** keep the bars of a zoom chart inside it when prices differ below the rounding ([cd434c7](https://github.com/OdynBrouwer/hass.tibber_prices/commit/cd434c71a49824f3ab4e26fdca89e79eb1b6c363))
* **cards:** keep the cards usable in WebViews without container queries ([#348](https://github.com/OdynBrouwer/hass.tibber_prices/issues/348)) ([ea27060](https://github.com/OdynBrouwer/hass.tibber_prices/commit/ea2706065e893592c9c5e4e4f428b4fb34203fb6))
* **cards:** keep the chart cursor tag clear of the switches on touch ([50b4a54](https://github.com/OdynBrouwer/hass.tibber_prices/commit/50b4a54dd395309c355a792f92f87886780ab1ab))
* **cards:** make the card windows and strips usable on phones ([#223](https://github.com/OdynBrouwer/hass.tibber_prices/issues/223)) ([c28ea9c](https://github.com/OdynBrouwer/hass.tibber_prices/commit/c28ea9cd738aef60dff11801dbcae4c9926cdf5d))
* **cards:** scale each day of the hour and part-of-day strips on its own and keep a narrow span's pointers on it ([8922460](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8922460f8f859bd415aabebd79757a175be0b6b9))
* **cards:** scale each day of the hour and part-of-day strips on its own and keep a narrow span's pointers on it ([8e3b2da](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8e3b2da89883ccba94f591f15c69b645cd7145f7))
* **cards:** show the back arrow in a card's detail window opened from a card window ([c199a14](https://github.com/OdynBrouwer/hass.tibber_prices/commit/c199a14b1c625eba15efdbff0e762af1d81a1bb0))
* **cards:** tell the two passes of the repeated hour apart when the clocks go back ([e9334cd](https://github.com/OdynBrouwer/hass.tibber_prices/commit/e9334cd651331215b08ddfc09f2a5b2d6e235a7d))
* **charts:** aggregate hourly chart data by clock hour ([89fd341](https://github.com/OdynBrouwer/hass.tibber_prices/commit/89fd3415f1a24fd962d71ddf8cfffdad0578079c))
* **charts:** read the data of the time-travel view a chart was made for ([42e2541](https://github.com/OdynBrouwer/hass.tibber_prices/commit/42e25418cc15953c2947a862bafd2ddc267e6a61))
* **ci:** dispatch docusaurus workflow from auto-tag ([5688698](https://github.com/OdynBrouwer/hass.tibber_prices/commit/5688698e522a3888a97eec8fa3808659bfb3e6b7))
* **ci:** rebase docs snapshot commit onto main before pushing ([4227b13](https://github.com/OdynBrouwer/hass.tibber_prices/commit/4227b1336894578e04c4b17c371b9a9670039722))
* **ci:** take the previous tag relative to the pushed tag, not HEAD ([e7858f2](https://github.com/OdynBrouwer/hass.tibber_prices/commit/e7858f209b0ad8565346ce41a33b874a6608612f))
* **config-flow:** pick the display unit of the home's currency when resetting the options ([00a6fd3](https://github.com/OdynBrouwer/hass.tibber_prices/commit/00a6fd30299a9e61bd1d8499ae958d19ec57735f))
* **config-flow:** reauthenticate a home without asking for the homes of other accounts ([#342](https://github.com/OdynBrouwer/hass.tibber_prices/issues/342)) ([f7939b1](https://github.com/OdynBrouwer/hass.tibber_prices/commit/f7939b18ceefa87cd2a983da75ac597aca2cc0d4))
* **config-flow:** show an error instead of failing on an unexpected problem ([21c50ec](https://github.com/OdynBrouwer/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* **config-flow:** tell rate limits and Tibber errors apart from a lost connection ([#381](https://github.com/OdynBrouwer/hass.tibber_prices/issues/381)) ([7da4b59](https://github.com/OdynBrouwer/hass.tibber_prices/commit/7da4b598d365ca86f5d4caf18e62151c9cda44a1))
* **coordinator:** ask for a new token when Tibber rejects it on the first setup ([21c50ec](https://github.com/OdynBrouwer/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* **coordinator:** cut the days on the home's timezone ([#397](https://github.com/OdynBrouwer/hass.tibber_prices/issues/397)) ([71fa0ca](https://github.com/OdynBrouwer/hass.tibber_prices/commit/71fa0ca155966763814297726c9efa30554eac94))
* **coordinator:** fetch prices of a contract that runs before its start date ([8294f63](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8294f6335028429c96d2bfa32e84dedb847e0b0f))
* **coordinator:** grow a period during relaxation only by intervals close to its price, however the candidates overlap it ([#368](https://github.com/OdynBrouwer/hass.tibber_prices/issues/368)) ([6262678](https://github.com/OdynBrouwer/hass.tibber_prices/commit/6262678ce2bef07c201724f5af93ec547ee31bb1))
* **coordinator:** keep extended periods from overlapping each other ([#364](https://github.com/OdynBrouwer/hass.tibber_prices/issues/364)) ([e2468d6](https://github.com/OdynBrouwer/hass.tibber_prices/commit/e2468d6fe3c89a76e0107889fb6c71d26e1d9e55))
* **coordinator:** keep the home's address, account data and full ID out of the logs ([21c50ec](https://github.com/OdynBrouwer/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* **coordinator:** let gap tolerance bridge intervals just outside flex ([#363](https://github.com/OdynBrouwer/hass.tibber_prices/issues/363)) ([cefc5a0](https://github.com/OdynBrouwer/hass.tibber_prices/commit/cefc5a00b7df215d2b6558b3a4aa454f78ce70c7))
* **coordinator:** smooth period outliers only against the period's direction ([#362](https://github.com/OdynBrouwer/hass.tibber_prices/issues/362)) ([4e2fa9f](https://github.com/OdynBrouwer/hass.tibber_prices/commit/4e2fa9f84effe59e1706ab4a2a70f920934065c3))
* **coordinator:** support contracts that have not started yet or have ended ([#235](https://github.com/OdynBrouwer/hass.tibber_prices/issues/235)) ([e4f94ee](https://github.com/OdynBrouwer/hass.tibber_prices/commit/e4f94eea7c71d35e765ed1c2c6480f386cac2a82))
* **coordinator:** take a grown period's relaxation attributes from its larger part, not from the piece added last ([#367](https://github.com/OdynBrouwer/hass.tibber_prices/issues/367)) ([6262678](https://github.com/OdynBrouwer/hass.tibber_prices/commit/6262678ce2bef07c201724f5af93ec547ee31bb1))
* **coordinator:** treat tomorrow's prices as available only once the whole day is there ([21c50ec](https://github.com/OdynBrouwer/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* count rolling windows and horizons in real hours through the repeated hour ([#407](https://github.com/OdynBrouwer/hass.tibber_prices/issues/407)) ([f843a87](https://github.com/OdynBrouwer/hass.tibber_prices/commit/f843a87b607a0f3074524d474e189c4f73403af0))
* **day-pattern:** let segments end where the next one takes over ([7ce7139](https://github.com/OdynBrouwer/hass.tibber_prices/commit/7ce713991c86a1c93f1652a45cad207e5f428350))
* **device:** unify device info across all platforms ([08080b1](https://github.com/OdynBrouwer/hass.tibber_prices/commit/08080b1df0133307436e71d4b8d9ddf3e36efc7b))
* **diagnostics:** redact identifying data from the diagnostics download ([3942f87](https://github.com/OdynBrouwer/hass.tibber_prices/commit/3942f87e870df5d057d6e4286c866151256c3a03))
* **find_cheapest_schedule:** retry valid window start after time gaps ([36e9cdf](https://github.com/OdynBrouwer/hass.tibber_prices/commit/36e9cdf4b904e44f7d383d95c72059df12ef73ff))
* **get_chartdata:** use proper statistics.median for chart metadata ([13b9870](https://github.com/OdynBrouwer/hass.tibber_prices/commit/13b9870f455e1895f91dbec68cc5879a42ae3283))
* **hacs:** hide the default branch, it cannot install with zip_release ([697d221](https://github.com/OdynBrouwer/hass.tibber_prices/commit/697d221b535ccd995856d4ac2e6d0ce19f948e92)), closes [#270](https://github.com/OdynBrouwer/hass.tibber_prices/issues/270)
* **i18n:** name the connection and chart export attributes, tidy the source ([5edcb7e](https://github.com/OdynBrouwer/hass.tibber_prices/commit/5edcb7e190a6bb3ce008a4b9d1e6cc86494d69b0))
* **i18n:** translate the rating sensors hint in the attribute rename notice ([a424821](https://github.com/OdynBrouwer/hass.tibber_prices/commit/a424821dfcfc52f7d4985644c41d6eaa208127e3))
* **interval_pool:** rebuild index after dead interval cleanup without empty groups ([ebcb9cf](https://github.com/OdynBrouwer/hass.tibber_prices/commit/ebcb9cfe776bc913efcc3de62ac0cbb8c139af61))
* **interval_pool:** stop DST fall-back extras from growing on every re-add ([d1641b9](https://github.com/OdynBrouwer/hass.tibber_prices/commit/d1641b9e2d723a16db1c45d9e23d80b3f5945826))
* **interval-pool:** protect the home's days in the home's time zone ([2b7ebf0](https://github.com/OdynBrouwer/hass.tibber_prices/commit/2b7ebf0a96ff94623f52155eae3cdec83a7b9635))
* **interval-pool:** select indexed timestamps instead of generating them ([69bbd87](https://github.com/OdynBrouwer/hass.tibber_prices/commit/69bbd873fa9284c761194a15d42c0d85ed044e82))
* **number:** name the data source on the runtime setting entities too ([#337](https://github.com/OdynBrouwer/hass.tibber_prices/issues/337)) ([8b1bbe7](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8b1bbe7219ad382b5b14997a48eb00adefe0ba69))
* **periods:** give the day's price range of a period the display unit ([2aaa04a](https://github.com/OdynBrouwer/hass.tibber_prices/commit/2aaa04a69b30d258c20216df534be2649d4647a0))
* **periods:** keep negative best-price windows strictly local ([10c83d6](https://github.com/OdynBrouwer/hass.tibber_prices/commit/10c83d672089001cd2bcd63bcfd2487a6d3a0883))
* **periods:** make flex a share of the gap between the daily extreme and the mean ([a854211](https://github.com/OdynBrouwer/hass.tibber_prices/commit/a8542118d323007cfb571fff86dd3c8a69b9e412)), closes [#259](https://github.com/OdynBrouwer/hass.tibber_prices/issues/259)
* **periods:** separate smoothed levels from period detection ([9cb5b35](https://github.com/OdynBrouwer/hass.tibber_prices/commit/9cb5b351849298891147a859518f43a188770a06))
* **periods:** stabilize best and peak period outputs ([bbcfdd4](https://github.com/OdynBrouwer/hass.tibber_prices/commit/bbcfdd4443ec072b0624c67a6351a09a5083ea6e))
* read a single value in the chart_export block as one value instead of single letters ([00a6fd3](https://github.com/OdynBrouwer/hass.tibber_prices/commit/00a6fd30299a9e61bd1d8499ae958d19ec57735f))
* **repairs:** force statistics-review issue visible on mode change ([e6ec54d](https://github.com/OdynBrouwer/hass.tibber_prices/commit/e6ec54d8c58b92e2ec8c9037c0569ae71acef362))
* **repairs:** keep repair issues across restarts and reloads ([#339](https://github.com/OdynBrouwer/hass.tibber_prices/issues/339)) ([9925c77](https://github.com/OdynBrouwer/hass.tibber_prices/commit/9925c77fa24cc677a19be942210bf122e59e5cc6))
* **repairs:** reliably show statistics-review issue on every HA restart ([09edcdb](https://github.com/OdynBrouwer/hass.tibber_prices/commit/09edcdb9a36f17e4996dd3767b704b0355cc20bf))
* **repairs:** respect dismissal of statistics-review repair issue ([5b5d5e7](https://github.com/OdynBrouwer/hass.tibber_prices/commit/5b5d5e73b02322b863567e5838a0b91a0218abf6))
* **scripts:** fall back to git-cliff when AI release notes are not valid ([2b0feda](https://github.com/OdynBrouwer/hass.tibber_prices/commit/2b0feda57cbb26f414b4c0775d9681330bac6a6d))
* **sensor:** show a time-travel view's own data in its chart sensors ([21c50ec](https://github.com/OdynBrouwer/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* **service-actions:** answer the scheduling actions in the currency of the home instead of always EUR ([00a6fd3](https://github.com/OdynBrouwer/hass.tibber_prices/commit/00a6fd30299a9e61bd1d8499ae958d19ec57735f))
* **service-actions:** keep the user data that refresh_user_data fetched instead of overwriting it with the older copy ([bfee720](https://github.com/OdynBrouwer/hass.tibber_prices/commit/bfee720ac309bc8313b972fe9666e04656182b39))
* **service-actions:** pick the home among loaded entries only ([#341](https://github.com/OdynBrouwer/hass.tibber_prices/issues/341)) ([258b433](https://github.com/OdynBrouwer/hass.tibber_prices/commit/258b43347e5e2301e5b3b8b9167ede7df8883e82))
* **service-actions:** reject devices of other integrations as a view ([#338](https://github.com/OdynBrouwer/hass.tibber_prices/issues/338)) ([365504d](https://github.com/OdynBrouwer/hass.tibber_prices/commit/365504dd44566cf8ce18517c53970cd728283129))
* **service-actions:** show the price levels in get_apexcharts_yaml charts of a view ([6d882cf](https://github.com/OdynBrouwer/hass.tibber_prices/commit/6d882cfd71d1a2489a91be4254d4b0e41cb07188))
* **service-actions:** start reauth when an action meets a rejected token ([21c50ec](https://github.com/OdynBrouwer/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* **services:** align search start to quarter boundary when current interval excluded ([2be6ed0](https://github.com/OdynBrouwer/hass.tibber_prices/commit/2be6ed067435ab5151ea2e24c5442094aee35b7b)), closes [#190](https://github.com/OdynBrouwer/hass.tibber_prices/issues/190)
* **services:** correct min_distance_from_avg direction for negative prices ([1b207f0](https://github.com/OdynBrouwer/hass.tibber_prices/commit/1b207f0db152ca3bef2dc7ddc860d5d3548df50a))
* **services:** name both homes when entry_id and view_id disagree ([ebb1d07](https://github.com/OdynBrouwer/hass.tibber_prices/commit/ebb1d0798793973d9a6f229ed40be0a4c49e261e))
* **services:** preserve service call data through coordinator data fetch ([#151](https://github.com/OdynBrouwer/hass.tibber_prices/issues/151)) ([db5d172](https://github.com/OdynBrouwer/hass.tibber_prices/commit/db5d172fb88478c7c0b04cab6001d3bc42d00f38))
* **services:** prevent plan_charging overcharge from segment-constraint bridging ([b8e40bf](https://github.com/OdynBrouwer/hass.tibber_prices/commit/b8e40bfa3b7358a5df90a793d3f26acb91de7846))
* **services:** prevent power_profile truncation during relaxation ([95004ef](https://github.com/OdynBrouwer/hass.tibber_prices/commit/95004efa2d16721ca4ecc981ad834cfc253c170c))
* **services:** snap every search boundary onto the quarter-hour grid ([1f93848](https://github.com/OdynBrouwer/hass.tibber_prices/commit/1f93848a26bb14676465b950d704bd70a166dc46))
* **services:** use injected now in resolve_search_range day offset ([1d065b1](https://github.com/OdynBrouwer/hass.tibber_prices/commit/1d065b11cdbcb46849658abb4d0994bdb2be70de))
* step and compare times in UTC through the repeated hour in periods and price windows ([#401](https://github.com/OdynBrouwer/hass.tibber_prices/issues/401)) ([4433205](https://github.com/OdynBrouwer/hass.tibber_prices/commit/443320577bfa7e0221cf736131f22629c4afd823))
* stop an entry without a home instead of asking for a new token ([#340](https://github.com/OdynBrouwer/hass.tibber_prices/issues/340)) ([87c93fd](https://github.com/OdynBrouwer/hass.tibber_prices/commit/87c93fda98b5d7548fe4d2a1f68478ee0be219e5))
* **time-travel:** detect reconfigured views against a config snapshot ([1a0b819](https://github.com/OdynBrouwer/hass.tibber_prices/commit/1a0b819c58972d304e4c478014eab5481048cf64))
* **time-travel:** explain why a zero-offset view is refused ([7fd2813](https://github.com/OdynBrouwer/hass.tibber_prices/commit/7fd28139e254a57ec6a26e19b776e1ed0ac557b9))
* **time-travel:** name a view after the home device, not the config entry ([07be6bc](https://github.com/OdynBrouwer/hass.tibber_prices/commit/07be6bc37f0341e6087671e1f362627bb72e08df))
* **translations:** correct message formatting in multiple language files ([e39d0be](https://github.com/OdynBrouwer/hass.tibber_prices/commit/e39d0be162007dd8f445ff796c7368c6fe758e9d))
* **translations:** stop calling ApexCharts Card unmaintained and require 3.0.0 ([#385](https://github.com/OdynBrouwer/hass.tibber_prices/issues/385)) ([5e2c68d](https://github.com/OdynBrouwer/hass.tibber_prices/commit/5e2c68d17cf4e07ba1922ab21a80f676aac1083f))
* **translations:** stop ICU from escaping the mismatch placeholders ([238a26f](https://github.com/OdynBrouwer/hass.tibber_prices/commit/238a26fc0313e8532698c04a70a85a513e1eece3))
* **translations:** stop recommending the archived ApexCharts Card ([#334](https://github.com/OdynBrouwer/hass.tibber_prices/issues/334)) ([581f06a](https://github.com/OdynBrouwer/hass.tibber_prices/commit/581f06a5ab5b286e8afad010220f1ab172bf3a36)), closes [#332](https://github.com/OdynBrouwer/hass.tibber_prices/issues/332)
* **translations:** translate token errors and explain every setup field ([#343](https://github.com/OdynBrouwer/hass.tibber_prices/issues/343)) ([bdd030f](https://github.com/OdynBrouwer/hass.tibber_prices/commit/bdd030fe4877d2440c1c908e1f507d709b56dad1))


### ⚡ More reliable

* **api:** wait as long as Tibber asks after a rate limit instead of retrying requests within one update ([bfee720](https://github.com/OdynBrouwer/hass.tibber_prices/commit/bfee720ac309bc8313b972fe9666e04656182b39))
* **cards:** load the dashboard cards gzip-compressed ([#278](https://github.com/OdynBrouwer/hass.tibber_prices/issues/278)) ([4e1d93e](https://github.com/OdynBrouwer/hass.tibber_prices/commit/4e1d93ebeb27643db6539d6656f4063893f7d1e6))
* **interval_pool:** run GC after touch-only interval updates ([361498b](https://github.com/OdynBrouwer/hass.tibber_prices/commit/361498b7f58f964d6b671ff527e8c6cf2e79f801))
* **interval_pool:** skip redundant API calls when prior fetch covers range ([db02f26](https://github.com/OdynBrouwer/hass.tibber_prices/commit/db02f262b6521ee43f91e89b9cb7a91166a22e35))
* **recorder:** also exclude the trend percentages and next-hours averages ([8fd78e8](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8fd78e82dee69eaa27cd19a1a3d92d4b923b2215))
* **recorder:** exclude more derived and repeated attributes from history ([98acc38](https://github.com/OdynBrouwer/hass.tibber_prices/commit/98acc3826d9f103a16800059d9f4fc1d2b348347))


### 📦 Updated dependencies

* **deps:** bump @swc/html from 1.15.43 to 1.16.22 in /docs/user ([#325](https://github.com/OdynBrouwer/hass.tibber_prices/issues/325)) ([0e6875f](https://github.com/OdynBrouwer/hass.tibber_prices/commit/0e6875f9c736a0504a10e7cb0e6da9dad638955a))
* **deps:** bump baseline-browser-mapping from 2.10.42 to 2.11.41 in /docs/user ([#327](https://github.com/OdynBrouwer/hass.tibber_prices/issues/327)) ([05def2a](https://github.com/OdynBrouwer/hass.tibber_prices/commit/05def2ab2dedcaf6a9eca420cb4d69d4b82ede84))
* **deps:** bump body-parser from 1.20.4 to 1.20.9 in /docs/user ([#313](https://github.com/OdynBrouwer/hass.tibber_prices/issues/313)) ([6931ab6](https://github.com/OdynBrouwer/hass.tibber_prices/commit/6931ab6b8f87ff05c4c9c3930dc9d44b626cbd17))
* **deps:** bump brace-expansion from 1.1.12 to 1.1.22 in /docs/user ([#320](https://github.com/OdynBrouwer/hass.tibber_prices/issues/320)) ([6d7f85f](https://github.com/OdynBrouwer/hass.tibber_prices/commit/6d7f85f14883b5be12fb68d3a055b781bd64141a))
* **deps:** bump browserslist from 4.28.5 to 4.29.6 in /docs/user ([#321](https://github.com/OdynBrouwer/hass.tibber_prices/issues/321)) ([29e5d26](https://github.com/OdynBrouwer/hass.tibber_prices/commit/29e5d26be98dacee3a45e96b6ff4125177fb706f))
* **deps:** bump compression from 1.8.1 to 1.8.2 in /docs/user ([#317](https://github.com/OdynBrouwer/hass.tibber_prices/issues/317)) ([717c96a](https://github.com/OdynBrouwer/hass.tibber_prices/commit/717c96aae1b07246e8bbc644b3982db83213c25d))
* **deps:** bump cross-spawn from 7.0.6 to 7.1.2 in /docs/user ([#331](https://github.com/OdynBrouwer/hass.tibber_prices/issues/331)) ([b44a968](https://github.com/OdynBrouwer/hass.tibber_prices/commit/b44a968d66967fbb56be99dab72bfb885788dcb0))
* **deps:** bump dompurify from 3.3.0 to 3.5.0 in /docs/user ([#306](https://github.com/OdynBrouwer/hass.tibber_prices/issues/306)) ([8ed2f98](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8ed2f989ac5dcd08bffdc9453bda59237679f620))
* **deps:** bump fast-uri from 3.1.0 to 3.1.9 in /docs/user ([#315](https://github.com/OdynBrouwer/hass.tibber_prices/issues/315)) ([b3fd05f](https://github.com/OdynBrouwer/hass.tibber_prices/commit/b3fd05f16f973fd75314b986fecb25c891cdd39f))
* **deps:** bump image-size from 2.0.2 to 2.3.0 in /docs/user ([#319](https://github.com/OdynBrouwer/hass.tibber_prices/issues/319)) ([8936bdb](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8936bdba648de8748d6667801af06c3055ee6da2))
* **deps:** bump joi from 17.13.3 to 17.13.9 in /docs/user ([#305](https://github.com/OdynBrouwer/hass.tibber_prices/issues/305)) ([c0135b2](https://github.com/OdynBrouwer/hass.tibber_prices/commit/c0135b23c7dc8c4b07095bf1835352b5ad39673d))
* **deps:** bump js-yaml from 4.1.1 to 4.3.2 in /docs/user ([#323](https://github.com/OdynBrouwer/hass.tibber_prices/issues/323)) ([06be63f](https://github.com/OdynBrouwer/hass.tibber_prices/commit/06be63f1357f6fe9c6fa57d6341e67da251c3487))
* **deps:** bump launch-editor from 2.12.0 to 2.14.2 in /docs/user ([#312](https://github.com/OdynBrouwer/hass.tibber_prices/issues/312)) ([f314a65](https://github.com/OdynBrouwer/hass.tibber_prices/commit/f314a65d90c460a476ac79da8bbaff72cb726fc4))
* **deps:** bump nanoid from 3.3.11 to 3.3.20 in /docs/user ([#326](https://github.com/OdynBrouwer/hass.tibber_prices/issues/326)) ([fa20d56](https://github.com/OdynBrouwer/hass.tibber_prices/commit/fa20d56669e29e3ff3b11d44bab822fdfecc31a1))
* **deps:** bump postcss from 8.5.8 to 8.5.34 in /docs/user ([#322](https://github.com/OdynBrouwer/hass.tibber_prices/issues/322)) ([94df8f3](https://github.com/OdynBrouwer/hass.tibber_prices/commit/94df8f3a171b2394f94e35244b946e423a4f5c19))
* **deps:** bump postcss-selector-parser from 7.1.4 to 7.2.1 in /docs/user ([#310](https://github.com/OdynBrouwer/hass.tibber_prices/issues/310)) ([54a5d89](https://github.com/OdynBrouwer/hass.tibber_prices/commit/54a5d899061d072bd75abb66505d62be648bdd83))
* **deps:** bump proxy-addr from 2.0.7 to 2.0.8 in /docs/user ([#318](https://github.com/OdynBrouwer/hass.tibber_prices/issues/318)) ([17a5185](https://github.com/OdynBrouwer/hass.tibber_prices/commit/17a51856dc731c72a73a888e32c04169ed19f664))
* **deps:** bump source-map-js from 1.2.1 to 1.3.0 in /docs/user ([#316](https://github.com/OdynBrouwer/hass.tibber_prices/issues/316)) ([8e9c06d](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8e9c06d0606e631c770cd1ee960c1bf05cb31ed8))
* **deps:** bump svgo from 3.3.3 to 3.3.5 in /docs/user ([#309](https://github.com/OdynBrouwer/hass.tibber_prices/issues/309)) ([8c98d68](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8c98d689a112a7cbe0255ca916e59041cad1b916))
* **deps:** bump webpack-dev-middleware from 7.4.5 to 7.4.6 in /docs/user ([#307](https://github.com/OdynBrouwer/hass.tibber_prices/issues/307)) ([dd23289](https://github.com/OdynBrouwer/hass.tibber_prices/commit/dd23289f8dae9dba52dedcfc0ccd3f83ad9d4945))
* **deps:** bump webpack-dev-server from 5.2.2 to 5.2.7 in /docs/user ([#324](https://github.com/OdynBrouwer/hass.tibber_prices/issues/324)) ([8b87010](https://github.com/OdynBrouwer/hass.tibber_prices/commit/8b87010f7afab97d544b44b71f9f977438b0c48f))
* **i18n:** generate the translated attribute names from one source ([2af1791](https://github.com/OdynBrouwer/hass.tibber_prices/commit/2af179156fe69ad5c300f6b69606e5311957d90f))


### Code refactoring

* **attributes:** rename attribute keys ending in % to _percent ([5dd3c5b](https://github.com/OdynBrouwer/hass.tibber_prices/commit/5dd3c5ba4e54bcb8e04959fe6542ba022c96cbe2))


### Maintenance

* set the next release to 1.1.0 ([#405](https://github.com/OdynBrouwer/hass.tibber_prices/issues/405)) ([7c12c69](https://github.com/OdynBrouwer/hass.tibber_prices/commit/7c12c693fe16f6c29c88ca8a5bf029665654381c))

## [1.0.0](https://github.com/jpawlowski/hass.tibber_prices/compare/v0.40.0...v1.0.0) (2026-12-12)


### ⚠ BREAKING CHANGES

* **binary_sensor:** relaxation_active, flat_days_detected and relaxation_incomplete are now always present, so a template that checks whether they are defined always finds them; check their value instead.

### 🎉 What's new

* **binary_sensor:** always show the period relaxation and flat-day attributes ([503737c](https://github.com/jpawlowski/hass.tibber_prices/commit/503737c1d931538090e007010befe20c7171bb54))
* **cards:** add price_decimals to the chart card for the prices in its head and on its curve ([#298](https://github.com/jpawlowski/hass.tibber_prices/issues/298)) ([87037c1](https://github.com/jpawlowski/hass.tibber_prices/commit/87037c17764750d7f1593cca5fe96f1a1c928a57)), closes [#293](https://github.com/jpawlowski/hass.tibber_prices/issues/293)
* **cards:** offer a reload when an update left a page with old cards ([#281](https://github.com/jpawlowski/hass.tibber_prices/issues/281)) ([0f00a56](https://github.com/jpawlowski/hass.tibber_prices/commit/0f00a56c1a531e567e6ec215e76c95031409f290))
* **coordinator:** log an unreachable Tibber at info instead of error ([be390d2](https://github.com/jpawlowski/hass.tibber_prices/commit/be390d2bc4656d6989d370a9330a2641235acf5b))
* deprecate the chart_export block in configuration.yaml in favor of the get_chartdata action ([00a6fd3](https://github.com/jpawlowski/hass.tibber_prices/commit/00a6fd30299a9e61bd1d8499ae958d19ec57735f))
* **entity:** show time-travel views as reached through their home device ([#336](https://github.com/jpawlowski/hass.tibber_prices/issues/336)) ([d11fa36](https://github.com/jpawlowski/hass.tibber_prices/commit/d11fa36b8e17bb9bd350b23280a848771bc55b3a))
* **manifest:** list the integration as a cloud service in Home Assistant ([00a6fd3](https://github.com/jpawlowski/hass.tibber_prices/commit/00a6fd30299a9e61bd1d8499ae958d19ec57735f))
* require Home Assistant 2026.12 or newer ([cfb04dc](https://github.com/jpawlowski/hass.tibber_prices/commit/cfb04dca2bb78053fd2136a996d1d889156e2cf1))
* **service-actions:** mark the scheduling actions as stable ([21c50ec](https://github.com/jpawlowski/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))


### 🐛 Fixed

* **api:** keep home IDs, names and addresses out of debug logs ([bfee720](https://github.com/jpawlowski/hass.tibber_prices/commit/bfee720ac309bc8313b972fe9666e04656182b39))
* **cards:** keep the cards usable in WebViews without container queries ([#348](https://github.com/jpawlowski/hass.tibber_prices/issues/348)) ([ea27060](https://github.com/jpawlowski/hass.tibber_prices/commit/ea2706065e893592c9c5e4e4f428b4fb34203fb6))
* **config-flow:** pick the display unit of the home's currency when resetting the options ([00a6fd3](https://github.com/jpawlowski/hass.tibber_prices/commit/00a6fd30299a9e61bd1d8499ae958d19ec57735f))
* **config-flow:** reauthenticate a home without asking for the homes of other accounts ([#342](https://github.com/jpawlowski/hass.tibber_prices/issues/342)) ([f7939b1](https://github.com/jpawlowski/hass.tibber_prices/commit/f7939b18ceefa87cd2a983da75ac597aca2cc0d4))
* **config-flow:** show an error instead of failing on an unexpected problem ([21c50ec](https://github.com/jpawlowski/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* **config-flow:** tell rate limits and Tibber errors apart from a lost connection ([#381](https://github.com/jpawlowski/hass.tibber_prices/issues/381)) ([7da4b59](https://github.com/jpawlowski/hass.tibber_prices/commit/7da4b598d365ca86f5d4caf18e62151c9cda44a1))
* **coordinator:** ask for a new token when Tibber rejects it on the first setup ([21c50ec](https://github.com/jpawlowski/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* **coordinator:** grow a period during relaxation only by intervals close to its price, however the candidates overlap it ([#368](https://github.com/jpawlowski/hass.tibber_prices/issues/368)) ([6262678](https://github.com/jpawlowski/hass.tibber_prices/commit/6262678ce2bef07c201724f5af93ec547ee31bb1))
* **coordinator:** keep extended periods from overlapping each other ([#364](https://github.com/jpawlowski/hass.tibber_prices/issues/364)) ([e2468d6](https://github.com/jpawlowski/hass.tibber_prices/commit/e2468d6fe3c89a76e0107889fb6c71d26e1d9e55))
* **coordinator:** keep the home's address, account data and full ID out of the logs ([21c50ec](https://github.com/jpawlowski/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* **coordinator:** let gap tolerance bridge intervals just outside flex ([#363](https://github.com/jpawlowski/hass.tibber_prices/issues/363)) ([cefc5a0](https://github.com/jpawlowski/hass.tibber_prices/commit/cefc5a00b7df215d2b6558b3a4aa454f78ce70c7))
* **coordinator:** smooth period outliers only against the period's direction ([#362](https://github.com/jpawlowski/hass.tibber_prices/issues/362)) ([4e2fa9f](https://github.com/jpawlowski/hass.tibber_prices/commit/4e2fa9f84effe59e1706ab4a2a70f920934065c3))
* **coordinator:** take a grown period's relaxation attributes from its larger part, not from the piece added last ([#367](https://github.com/jpawlowski/hass.tibber_prices/issues/367)) ([6262678](https://github.com/jpawlowski/hass.tibber_prices/commit/6262678ce2bef07c201724f5af93ec547ee31bb1))
* **coordinator:** treat tomorrow's prices as available only once the whole day is there ([21c50ec](https://github.com/jpawlowski/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* **number:** name the data source on the runtime setting entities too ([#337](https://github.com/jpawlowski/hass.tibber_prices/issues/337)) ([8b1bbe7](https://github.com/jpawlowski/hass.tibber_prices/commit/8b1bbe7219ad382b5b14997a48eb00adefe0ba69))
* read a single value in the chart_export block as one value instead of single letters ([00a6fd3](https://github.com/jpawlowski/hass.tibber_prices/commit/00a6fd30299a9e61bd1d8499ae958d19ec57735f))
* **repairs:** keep repair issues across restarts and reloads ([#339](https://github.com/jpawlowski/hass.tibber_prices/issues/339)) ([9925c77](https://github.com/jpawlowski/hass.tibber_prices/commit/9925c77fa24cc677a19be942210bf122e59e5cc6))
* **sensor:** show a time-travel view's own data in its chart sensors ([21c50ec](https://github.com/jpawlowski/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* **service-actions:** answer the scheduling actions in the currency of the home instead of always EUR ([00a6fd3](https://github.com/jpawlowski/hass.tibber_prices/commit/00a6fd30299a9e61bd1d8499ae958d19ec57735f))
* **service-actions:** keep the user data that refresh_user_data fetched instead of overwriting it with the older copy ([bfee720](https://github.com/jpawlowski/hass.tibber_prices/commit/bfee720ac309bc8313b972fe9666e04656182b39))
* **service-actions:** pick the home among loaded entries only ([#341](https://github.com/jpawlowski/hass.tibber_prices/issues/341)) ([258b433](https://github.com/jpawlowski/hass.tibber_prices/commit/258b43347e5e2301e5b3b8b9167ede7df8883e82))
* **service-actions:** reject devices of other integrations as a view ([#338](https://github.com/jpawlowski/hass.tibber_prices/issues/338)) ([365504d](https://github.com/jpawlowski/hass.tibber_prices/commit/365504dd44566cf8ce18517c53970cd728283129))
* **service-actions:** start reauth when an action meets a rejected token ([21c50ec](https://github.com/jpawlowski/hass.tibber_prices/commit/21c50ec91d1b917b7b8f076eb2558345444cb826))
* stop an entry without a home instead of asking for a new token ([#340](https://github.com/jpawlowski/hass.tibber_prices/issues/340)) ([87c93fd](https://github.com/jpawlowski/hass.tibber_prices/commit/87c93fda98b5d7548fe4d2a1f68478ee0be219e5))
* **translations:** stop recommending the archived ApexCharts Card ([#334](https://github.com/jpawlowski/hass.tibber_prices/issues/334)) ([581f06a](https://github.com/jpawlowski/hass.tibber_prices/commit/581f06a5ab5b286e8afad010220f1ab172bf3a36)), closes [#332](https://github.com/jpawlowski/hass.tibber_prices/issues/332)
* **translations:** translate token errors and explain every setup field ([#343](https://github.com/jpawlowski/hass.tibber_prices/issues/343)) ([bdd030f](https://github.com/jpawlowski/hass.tibber_prices/commit/bdd030fe4877d2440c1c908e1f507d709b56dad1))


### ⚡ More reliable

* **api:** wait as long as Tibber asks after a rate limit instead of retrying requests within one update ([bfee720](https://github.com/jpawlowski/hass.tibber_prices/commit/bfee720ac309bc8313b972fe9666e04656182b39))
* **cards:** load the dashboard cards gzip-compressed ([#278](https://github.com/jpawlowski/hass.tibber_prices/issues/278)) ([4e1d93e](https://github.com/jpawlowski/hass.tibber_prices/commit/4e1d93ebeb27643db6539d6656f4063893f7d1e6))


### 📦 Updated dependencies

* **deps:** bump @swc/html from 1.15.43 to 1.16.22 in /docs/user ([#325](https://github.com/jpawlowski/hass.tibber_prices/issues/325)) ([0e6875f](https://github.com/jpawlowski/hass.tibber_prices/commit/0e6875f9c736a0504a10e7cb0e6da9dad638955a))
* **deps:** bump baseline-browser-mapping from 2.10.42 to 2.11.41 in /docs/user ([#327](https://github.com/jpawlowski/hass.tibber_prices/issues/327)) ([05def2a](https://github.com/jpawlowski/hass.tibber_prices/commit/05def2ab2dedcaf6a9eca420cb4d69d4b82ede84))
* **deps:** bump body-parser from 1.20.4 to 1.20.9 in /docs/user ([#313](https://github.com/jpawlowski/hass.tibber_prices/issues/313)) ([6931ab6](https://github.com/jpawlowski/hass.tibber_prices/commit/6931ab6b8f87ff05c4c9c3930dc9d44b626cbd17))
* **deps:** bump brace-expansion from 1.1.12 to 1.1.22 in /docs/user ([#320](https://github.com/jpawlowski/hass.tibber_prices/issues/320)) ([6d7f85f](https://github.com/jpawlowski/hass.tibber_prices/commit/6d7f85f14883b5be12fb68d3a055b781bd64141a))
* **deps:** bump browserslist from 4.28.5 to 4.29.6 in /docs/user ([#321](https://github.com/jpawlowski/hass.tibber_prices/issues/321)) ([29e5d26](https://github.com/jpawlowski/hass.tibber_prices/commit/29e5d26be98dacee3a45e96b6ff4125177fb706f))
* **deps:** bump compression from 1.8.1 to 1.8.2 in /docs/user ([#317](https://github.com/jpawlowski/hass.tibber_prices/issues/317)) ([717c96a](https://github.com/jpawlowski/hass.tibber_prices/commit/717c96aae1b07246e8bbc644b3982db83213c25d))
* **deps:** bump cross-spawn from 7.0.6 to 7.1.2 in /docs/user ([#331](https://github.com/jpawlowski/hass.tibber_prices/issues/331)) ([b44a968](https://github.com/jpawlowski/hass.tibber_prices/commit/b44a968d66967fbb56be99dab72bfb885788dcb0))
* **deps:** bump dompurify from 3.3.0 to 3.5.0 in /docs/user ([#306](https://github.com/jpawlowski/hass.tibber_prices/issues/306)) ([8ed2f98](https://github.com/jpawlowski/hass.tibber_prices/commit/8ed2f989ac5dcd08bffdc9453bda59237679f620))
* **deps:** bump fast-uri from 3.1.0 to 3.1.9 in /docs/user ([#315](https://github.com/jpawlowski/hass.tibber_prices/issues/315)) ([b3fd05f](https://github.com/jpawlowski/hass.tibber_prices/commit/b3fd05f16f973fd75314b986fecb25c891cdd39f))
* **deps:** bump image-size from 2.0.2 to 2.3.0 in /docs/user ([#319](https://github.com/jpawlowski/hass.tibber_prices/issues/319)) ([8936bdb](https://github.com/jpawlowski/hass.tibber_prices/commit/8936bdba648de8748d6667801af06c3055ee6da2))
* **deps:** bump joi from 17.13.3 to 17.13.9 in /docs/user ([#305](https://github.com/jpawlowski/hass.tibber_prices/issues/305)) ([c0135b2](https://github.com/jpawlowski/hass.tibber_prices/commit/c0135b23c7dc8c4b07095bf1835352b5ad39673d))
* **deps:** bump js-yaml from 4.1.1 to 4.3.2 in /docs/user ([#323](https://github.com/jpawlowski/hass.tibber_prices/issues/323)) ([06be63f](https://github.com/jpawlowski/hass.tibber_prices/commit/06be63f1357f6fe9c6fa57d6341e67da251c3487))
* **deps:** bump launch-editor from 2.12.0 to 2.14.2 in /docs/user ([#312](https://github.com/jpawlowski/hass.tibber_prices/issues/312)) ([f314a65](https://github.com/jpawlowski/hass.tibber_prices/commit/f314a65d90c460a476ac79da8bbaff72cb726fc4))
* **deps:** bump nanoid from 3.3.11 to 3.3.20 in /docs/user ([#326](https://github.com/jpawlowski/hass.tibber_prices/issues/326)) ([fa20d56](https://github.com/jpawlowski/hass.tibber_prices/commit/fa20d56669e29e3ff3b11d44bab822fdfecc31a1))
* **deps:** bump postcss from 8.5.8 to 8.5.34 in /docs/user ([#322](https://github.com/jpawlowski/hass.tibber_prices/issues/322)) ([94df8f3](https://github.com/jpawlowski/hass.tibber_prices/commit/94df8f3a171b2394f94e35244b946e423a4f5c19))
* **deps:** bump postcss-selector-parser from 7.1.4 to 7.2.1 in /docs/user ([#310](https://github.com/jpawlowski/hass.tibber_prices/issues/310)) ([54a5d89](https://github.com/jpawlowski/hass.tibber_prices/commit/54a5d899061d072bd75abb66505d62be648bdd83))
* **deps:** bump proxy-addr from 2.0.7 to 2.0.8 in /docs/user ([#318](https://github.com/jpawlowski/hass.tibber_prices/issues/318)) ([17a5185](https://github.com/jpawlowski/hass.tibber_prices/commit/17a51856dc731c72a73a888e32c04169ed19f664))
* **deps:** bump source-map-js from 1.2.1 to 1.3.0 in /docs/user ([#316](https://github.com/jpawlowski/hass.tibber_prices/issues/316)) ([8e9c06d](https://github.com/jpawlowski/hass.tibber_prices/commit/8e9c06d0606e631c770cd1ee960c1bf05cb31ed8))
* **deps:** bump svgo from 3.3.3 to 3.3.5 in /docs/user ([#309](https://github.com/jpawlowski/hass.tibber_prices/issues/309)) ([8c98d68](https://github.com/jpawlowski/hass.tibber_prices/commit/8c98d689a112a7cbe0255ca916e59041cad1b916))
* **deps:** bump webpack-dev-middleware from 7.4.5 to 7.4.6 in /docs/user ([#307](https://github.com/jpawlowski/hass.tibber_prices/issues/307)) ([dd23289](https://github.com/jpawlowski/hass.tibber_prices/commit/dd23289f8dae9dba52dedcfc0ccd3f83ad9d4945))
* **deps:** bump webpack-dev-server from 5.2.2 to 5.2.7 in /docs/user ([#324](https://github.com/jpawlowski/hass.tibber_prices/issues/324)) ([8b87010](https://github.com/jpawlowski/hass.tibber_prices/commit/8b87010f7afab97d544b44b71f9f977438b0c48f))

## [0.40.0](https://github.com/jpawlowski/hass.tibber_prices/compare/v0.39.1...v0.40.0) (2026-11-22)

### ⚠️ Before You Update: Some Attribute Names Change

- **Attributes that ended in `_%` now end in `_percent`**, for example `rating_difference_%` → `rating_difference_percent`. They belong to the best and peak price period sensors and to the trend, rating and volatility sensors.

**What this means for you:** If a template, automation or dashboard card reads one of these attributes, change the name. After the update, a notice in **Settings → Repairs** lists every renamed attribute.

### 🎉 What's New

- **Attribute names in your language.** The more-info dialog now shows attribute names translated into English, German, Norwegian, Dutch and Swedish instead of the technical key, for example "Difference from daily maximum (%)". The dialog sorts attributes by their displayed name, so the order differs per language.

### 🐛 Fixed

- **Diagnostics files no longer contain personal data.** The home's address, coordinates, home ID, names and account email are removed from the diagnostics download, so you can attach it to a public issue.
- **The connection sensor and the chart export show readable attribute names** instead of raw keys.
- **The chart export no longer fills the database.** Its full result was stored in the history; now only the attributes it declares are kept, and unknown attributes of other entities aren't stored either.
- **The attribute rename notice reads fully in your language.** Its hint about the rating sensors was still in English in the German, Norwegian, Dutch and Swedish texts.

### ⚡ More Reliable

- **The Home Assistant database grows more slowly.** Attributes that repeat the state or can be recalculated from the recorded prices are no longer kept in the history, for example the trend percentages, next-hours averages, volatility statistics and timing minutes. The states and the main numbers stay in the history, and rows already stored are unchanged.
