# ROADMAP — UGCMarket

Obchod „Ol1n Market“ (market.ol1n.com) s 3D modely z UGC Factory: Go API, SvelteKit PWA, Postgres na JODĚ.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: rozestavěné (free flow hotový, placený prodej ne)
- Poslední commit 2026-11-17

## Zbývá

- [ ] Produkční nasazení: tunel `market-nas`, dataset pro data, `make deploy-nas`, ověření free flow na produkci, magic link přes Resend (`Prompts/01-PLAN-dalsi-kroky.md` etapa C; 6 položek)
- [ ] Platby: Stripe Checkout + webhook (idempotence přes `payment_events`), BTCPay (BTC/Lightning), komerční licence jako druhá cena, souhlas se ztrátou práva na odstoupení (`Prompts/01-PLAN-dalsi-kroky.md` etapa D; `api/internal/shop/payments.go` má jen Free provider)
- [ ] Právní kontrola textů licencí (jsou DRAFT) před placeným prodejem; ruční refund a reklamace do 14 dnů jako admin akce
- [ ] Fáze 3 rozšíření: Creator Store listing, „Publikovat do mého Robloxu“ přes Open Cloud OAuth, bundly a slevové kódy, metriky do Discord bota, promo přes OpenClaw (`Prompts/00-ROBLOXMARKET_PLAN.md:188-191`)
- [ ] Návod `/guide` pro zákazníky: Studio průchod hotový (11/2026); vady assetů sf3d/trellis se opravují v UGC Factory (`docs/STUDIO_RUNBOOK.md`)
- [ ] Snapchat pokus: etapa 0 (dočíst rešerši) a etapa 1 po rozjetí placeného prodeje (`Prompts/03-PLAN-snapchat.md`)
- [ ] Otevřená rozhodnutí R1–R7 pro Olina (`Prompts/00-ROBLOXMARKET_PLAN.md` §9; stav neověřen, nezaškrtnuté položky etapy A v `Prompts/01` jsou zčásti zastaralé)

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
