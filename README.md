# mod-ah-bot-plus

Fork of [mod-ah-bot-plus](https://github.com/NathanHandley/mod-ah-bot-plus) by Nathan Handley, which runs bots that stock the auction house and buy what players list. This fork stops the buyer bot from paying more than a vendor charges and gives it its own price list.

<!-- screenshot: The auction house stocked by the seller bots (docs/mod-ah-bot-plus.png) -->

- The vendor price cap counts only items sold for gold and applies per item times the stack size.
- Items that vendors sell for 0 copper are never bought.
- `AuctionHouseBot.Buyer.ValueOverride.Items` sets buyer-only prices, so seller prices can change without changing what the buyer pays.

## Install

Clone into `modules/mod-ah-bot-plus` of your AzerothCore source, re-run CMake, and rebuild. Copy `conf/mod_ahbot.conf.dist` to `mod_ahbot.conf`, then set `AuctionHouseBot.GUIDs` to a spare character and turn on the seller or buyer.

Maintained for [Tofu Worldview](https://github.com/Tofu-Worldview-AzerothCore).
