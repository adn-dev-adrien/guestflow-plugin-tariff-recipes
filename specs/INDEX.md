# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## pricing

- `tariff-recipes` — declarative recipe documents (seasons, calendar language, prices, discount curves, min stay, changeover) previewed and applied transactionally per property; horizon extended daily; Aventura Lodge recipe, extra-guest per night, whole-euro channel grid. Code: `server/src/plugins/tariff-recipes/` (+ `server/src/plugins/tariff-recipes/localRecipes.js`, bundled recipes copied to the data dir), `server/src/domains/pricing/utils/changeover.js`, `client/src/plugins/tariff-recipes/`.
- `tariff-events-and-extra-guest-tiers` — recipes may declare per-night extra-guest tier tables (no ratio stacking) and named recurring events with per-year declared dates; missing years flagged on card and Dashboard. Code: `server/src/plugins/tariff-recipes/seasonPlan.js`, `server/src/domains/catalogue/utils/extraGuestTiers.js`, `client/src/plugins/tariff-recipes/TariffRecipeCard.jsx`.
- `tariff-recipe-gite` — the Gîte's whole tariff as recipe `gite-2027`: net floor pivot, week-based degressivity, six-rule calendar, festive premium seasons, 2-night minimum, no changeover. Code: `server/src/plugins/tariff-recipes/recipes/gite-2027.json`, `server/src/plugins/tariff-recipes/tests/gite-recipe-end-to-end.unit.test.js`.
- `tariff-recipe-platform-cleaning-fee` — a recipe's `cleaning` block stores per-channel net-to-recover cleaning fees; platform grid shows the grossed-up «Ménage / séjour» column; unknown channels skipped. Code: `server/src/plugins/tariff-recipes/platformCleaningFee.js`, `client/src/components/PlatformPriceCard.jsx`.
- `tariff-change-journal` — dated journal of tariff changes (recipe applications and manual entries) to measure their effect on bookings. Code: `server/src/domains/pricing/models/tariffChangeJournalModel.js`, `server/src/plugins/tariff-recipes/controller.js`, `client/src/plugins/tariff-recipes/TariffChangeJournal.jsx`.
