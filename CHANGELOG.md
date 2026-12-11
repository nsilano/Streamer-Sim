# Changelog

Newest first. Every pushed update adds an entry here (see "Changelog rule" in CLAUDE.md).
Save version is noted when it changes (older saves are ignored).

**Build numbers:** "Build N" is the number you see in TestFlight (it is the TestFlight workflow's run number). New work
collects under "Unreleased" and moves under a new "Build N" heading, with the date and commit, when a build is uploaded.
Builds 16 and 17 were the same code.

## Unreleased (feature branch `claude/stream-empire-ios-setup-7nzt9v`)

### Much cheaper renewals
- Renewing a license now costs about a quarter of what you paid per year (it was 80%), instead of re-buying it at today's audience prices. A popularity jump adds at most 50 points on top, famous titles add a little more, and longer terms are cheaper per year (5 years is 20% off). Renewing a big library no longer costs hundreds of millions, and the auto-renew styles accept far more renewals.

## Build 26 (TestFlight, 2026-11-16) - 7c1ce3f
### Map declutter
- The map no longer piles markers and names on top of each other. Markers appear only for countries big enough to hold one at the current zoom (plus anything live, launching or selected), names show only where they fit, and you can zoom in twice as far (16x) to separate tiny neighbours like the Balkans or the Caribbean. Tapping now picks the country outline you touched, falling back to the nearest marker only for very small countries.

### World screen fix
- The World screen no longer floats in the middle with black space above and below: the background now fills the screen, the page scrolls, and a "Ready to launch" list under the map shows the five biggest markets you can open right now.

## Build 25 (TestFlight, 2026-11-16) - c32fc1c
### Appeal curve, rivals and exploit fixes (save version 34)
- **Content appeal:** 25 titles is no longer almost full appeal. A core of about 25 good titles still gets you most of the way (about 70%), but the last stretch needs hundreds: roughly 90% at 300 titles and 98% at 1,000. Big libraries finally matter.
- **Free and very cheap plans:** the sign-up bonus for low prices is capped, and a free ad tier no longer swallows nearly every new subscriber.
- **Rival poaching:** a rival only pulls customers away when it really charges less than you, in proportion to the gap.
- **Closed markets (China, Iran, Cuba):** Iran and Cuba now need an unlock (Iran 1.5M subscribers or 35 titles, Cuba 1M or 25) and cost more to launch ($18M and $4M). Rivals start entering them after about five years.
- **Takeovers:** inherited countries cost half a launch to integrate (tiny footprints are skipped), and a failed bid locks you out of bidding for 26 weeks.
- **Money:** the overdraft now costs 12% a year in interest, and a new "credit 80% used" alert stops the sim even on the default setting. Promotion stacking is capped at doubling sign-ups, and campaigns cost more as your audience grows. Refused license negotiations now cost an 8-week lockout and +12% price. Titles licensed out still count toward the catalog-size price curve.
- **Staff:** pay above market can no longer push a department past its level cap.
- **Capacity:** up to 8 datacenters and 40 cloud blocks per region, so a huge audience is possible.
- Dividends, buybacks, price changes, firing and releasing cloud are blocked after game over, and listing refresh got faster.

### Playtest fixes
- Renewals no longer get cheaper and cheaper each time you renew a title; the per-year price stays anchored.
- License-out fees no longer count as steady yearly revenue (they inflated credit limits, valuation and IPO eligibility), and they scale with your audience more gently, so flipping output-deal titles can't print money.
- A season finishing while its show is licensed out no longer creates a duplicate show; licensing a show out is blocked while a new season is in production.
- Buying then selling a rival's shares in one turn can't profit any more, and an IPO followed by a buyback is no longer free money (buybacks cost 1.5x).
- Very high prices now drive churn much harder (up to 5x), so gouging an installed base stops being a free win.
- Challenge scores ignore borrowed cash. Bad numbers (NaN prices, infinite marketing) are rejected, and dividends and buybacks stop after game over.
- Switching is now fair both ways: you can lose as many customers to a better rival as you can win from a worse one (the weekly loss cap rose from 0.15% to 0.3%).
- Auto-scale servers no longer rent and release the same block every week. Chirp no longer treats a rival's story as yours just because your company name is part of its name.

### Chart dates
- The Dashboard chart's date labels now start at the very first week of your game and run evenly to the latest week (with the year), instead of only marking each January, so it's clear the "All time" view covers everything. There's a little padding at both ends so the first and last labels aren't cut off.

### 132 countries (save version 33)
- 82 more countries to go live in, bringing the map to 132 markets: more of Europe (Russia, Ukraine, Hungary, the Baltics, the Balkans, the Caucasus...), Latin America and the Caribbean, the Middle East (Iran, Iraq, Kuwait...), Asia (China, Bangladesh, Kazakhstan, Cambodia, Myanmar...) and Africa (Algeria, Ethiopia, Tanzania, Angola, Senegal...). Each has its own language, size, fair price, launch cost and regulatory risk, and 28 new languages exist for dubs and subtitles.
- China (launch cost $45M, needs 5M subscribers and 60 titles) and Russia (1M subscribers and 30 titles) unlock late. China, Iran and Cuba are closed to rival streamers, so they are yours alone once you get in, but they can't be your starting country.
- Rivals' totals now spread over more countries, so they're thinner everywhere. The goal "all markets" now means all 132.
- Old saves are ignored (save version 33).

### Map fix
- Norway's marker and label sat on top of Sweden, because the map used the middle of all Norway's land (including far-away Svalbard). Markers now sit on each country's main landmass. Norway, Canada, the US, Chile, Indonesia, New Zealand, India, Italy, the UK, Japan, Morocco and Sweden were nudged.

### Dubs and subtitles without the chores (save version 32)
- New Company > Dubs & subs screen. **Automatic:** pick Subtitles (Off / Every title) and Dubbing (Off / Top titles / Every title) once; every week your team localizes the catalog for the languages of the countries you operate in, within a weekly budget you type. New games start with subtitles on. **Do it now:** one tap subtitles the whole catalog for every language of your live markets, or dubs your top 20 titles per language, with the price shown. **Coverage** shows how far along each language is.
- The per-country buttons and per-title pickers still exist for fine control.

### No more regional blocking
- Removed regional blocking entirely: no banned genres, no strict-country local edits, and no territory-limited licenses. Every title plays in every market you operate in, new licenses are always worldwide, and the "title-market pairs are blocked" warning, the "Not playing in" list and the edit and worldwide-rights buttons are gone. Titles can still be marked mature, which only affects how audiences see them.

### Chirp fixes
- Rivals only post their own news (launches, milestones, prices, deals). Stories about customers switching away from a rival now come from a third-party account ("Viewer Watch") instead of the rival itself.
- Removed the notification badges: the red counts on the tab bar, the "Chirp (N)" count and the unread dots.

### Realistic build times
- A datacenter now takes 72 weeks (about 17 months) to build instead of 8. Apps take 30 weeks (iOS/Android), 52 (smart TV) and 64 (consoles). Launching a new country takes 16 weeks instead of 4, and extra plans take 8 (ad) or 12 (premium) weeks. Engineering staff still shave time off builds, but never more than half. Rented cloud capacity stays instant.
- Plan ahead: growth comes slower now, so launch markets and start big builds earlier. Existing saves keep the build times they already started with.

### Map layout, Prices screen, sim stops off the dashboard
- **World map:** the map box now hugs the map instead of leaving huge dark bars above and below it.
- **Prices moved to Company:** a new Prices tile (Company tab) with the same-price-everywhere tool, the scale-to-fair-price slider and, new, every live country's own prices per tier with its fair price and how far you are from it. The old Prices button on the World screen is gone.
- **Auto-advance stops when you leave the Dashboard:** switching tabs, or opening a screen from the dashboard, pauses the sim. Press Play again when you're back.

## Build 24 (TestFlight, 2026-11-11) - 658fe11
### Chirp, seasons, reputation and less micromanaging (save version 31)
- **Chirp:** the news is now a social feed. Every story is a post with an author, hashtags and likes/reposts/replies, and stories about you pull a reply from a fan or a critic that follows your reputation. It replaces the News view in the Rivals tab.
- **Seasons:** winter and the holidays bring more sign-ups and less churn, summer slows things down (milder in the south and tropics). News flags the holiday rush, the summer slowdown and the return indoors.
- **Reputation:** the brand-trust bar is now called Reputation. Changing any policy moves it straight away (harsh options cost reputation, friendly ones earn it back) and shows the change in the policy news.
- **Fewer stops, more automation:** Settings > Automation lets you choose what stops the sim: only disasters (new default: game over, out of cash, servers at full capacity), important things too, or everything. Servers can scale themselves: cloud is rented when a region passes 85% load and given back when quiet.
- **Licensing manager renewals:** new renewal rules (term of 1-5 years, a quality bar, let the weakest 10/25/50% lapse, always keep sought-after titles) plus a per-title "Include in auto-renew" switch on each title.
- **Smarter manager:** renewals now follow your finances. Rich and profitable (cash of $5M+, 20+ weeks of costs, making money) renews everything without hesitation, up to 3x the old price. Short on cash or losing money, it only renews quality 60+ titles at no more than you paid, lets the weakest 25% lapse and keeps a bigger cash cushion. An Adapt to my finances switch in the renewal rules turns it off and shows the current mode.
- **Company tab:** the tiles are compact, one row of icon + title + one line, in a single grid.
- Fixed: the older tests for Shop now and subtitles after a dub match the new rules.

### Bug fixes from the playtest bots (save version 30)
- Licensing manager: pressing Shop now several times in one week no longer stacks the weekly budget. A seller who walked away from talks can't be bought from until the block ends.
- Titles licensed out to a rival no longer lose an extra week of rights and age when they return.
- Policy running costs now scale with difficulty; policy sign-up boosts respect each market's subscriber ceiling.
- Takeovers: you can't buy or sell shares in a company while your bid for it is pending; acquired cash is capped; acquired library titles are no longer treated as your originals; rival-bundle deals end when the last rival in that country is gone.
- Leaving a market or ending an output deal needs the cash; those and other CEO actions are blocked after the game ends. Borrowed money no longer raises your own credit limit.
- Output deals deliver titles of the deal's genre and don't double count their fees. Movie sequels in the same franchise get unique numbers. Subtitles can't be bought for a language a title is already dubbed in.
- Server prices shown in Tech now match what you are charged. Territory extensions use the same price multipliers as licenses.
- Batches of expiring or expired licenses show as one alert instead of hundreds. Expiry alerts also catch titles that come back from a loan with little time left.
- Buybacks and dividends are no longer counted as operating costs. Titles nobody watched now show up as weakest in the Content tab.

### Titles without limit (now 30,000+)
- Beyond the hand-written parodies, new titles are now puns on real movies and shows ("The Godfather Cheese", "Rocky Meets Jaws", "Breaking Bad Salad"), built from ~1,200 famous movie/show names and ~190 twists: hundreds of thousands of combinations, never a real title on its own.
- The plain name generator (250+ adjectives, 290+ nouns and about a dozen templates per genre, so well over 30,000 unique titles exist (a test generates 30,000 with no duplicates and almost no numbered repeats).
- Content > Catalog has search, a genre filter and sorting (Best, Most watched, Newest, Expiring first, A to Z), and shows 60 titles at a time ("Show 60 more"), so a 20,000-title library stays fast.
- Autosave batches itself for libraries over 1,500 titles (written at most every couple of seconds) so huge saves don't lag the game.
- Another ~360 hand-written drama parodies, and once most of a genre's parodies are in use (huge catalogs) the market invents original-sounding titles ("The Crimson Harbor") instead of repeating parodies with sequel numbers. An 8,000-title library now has unique names, with numbered repeats a minority.

## Build 23 (TestFlight, 2026-11-11) - 5560c34

### Catalog limits and bigger-catalog pricing (save v29)
- Licensing manager: new "Catalog size" setting in every style: Auto (the style's own target), Set a limit (you pick the number), or No limit.
- Licensing prices climb once your catalog passes 300 titles: about x1.6 at 1,000, x3.3 at 2,000, x9 at 4,000, x27 at 8,000 (a Netflix-sized library, affordable only to a giant) and x52 at 12,000. Nobody can own everything; cost is the natural brake. The licensing screen warns you as you approach and shows the multiplier.
- Built for a very big library: the manager signs up to 3 / 6 / 15 titles a week (Passive / Moderate / Aggressive), and the market can show up to 94 offers at once (8 scouting levels instead of 3) and refills faster.

### Emergency brake: pause new sign-ups (save v28)
- A "Pause all new sign-ups" switch on the Dashboard shuts off new subscribers everywhere (existing subscribers stay and keep paying; marketing still costs money). Each region on Company > Tech & team also has its own switch.
- When servers pass 90% or 100% in a region, the red pause panel offers a one-tap "Pause new sign-ups in <region>".
- Customers switching over from rivals are blocked too while the brake is on, and the advisor reminds you if you leave it on.

## Build 22 (TestFlight, 2026-11-11) - 92d32d6

### Thousands more titles
- The licensable library grew from 355 to roughly 3,900 parody titles (about 760 more drama, 620 comedy, 510 action, 430 kids, 310 anime, 240 reality, 250 docs and 450 local-language titles in a dozen-plus languages). Names no longer repeat for a very long time, and sequel-numbered repeats ("... II") are rare.


## Build 21 (TestFlight, 2026-11-11) - 27f4748

### Cleaner screens (nothing removed)
- Company is now a hub: your cash at the top, then tiles in three groups. Money: Finances, Funding, Earnings & corporate. Operations: Tech & team, Product. Growth & strategy: Promotions, Policies, Deals.
- Loans, investors, IPO, ownership and stakes in rivals moved together into one Funding screen.
- The old long Business page is split into tabs: Earnings, Deals (output deals, sports, bundles, acquisitions) and Product (features, ad load).
- Dashboard: one "Needs your attention" card (expiring licenses plus the top 3 suggestions, with "See all") replaces the separate expiring card, advice banners, advisor link and promotion link.
- Content: auto-renew and expiry-alert settings moved behind the sliders button in the header, so the catalog opens straight to your titles.

### Expiry alerts you control (save v27)
- New setting next to Auto-renew: "When a license is about to expire": Stop the sim, Just show it (new games start here) or Ignore.
- Just show it never pauses: expiring titles appear on the Dashboard card and in the news.
- Stop the sim now pauses at most once every 4 weeks, when a license your auto-renew style didn't take hits 4 weeks left, and lists everything expiring within 8 weeks in one sheet (no more stops at 12 and 1 week).

### Clearer finances early on
- The staff cost line is now called "Core team, staff & overhead", and with nobody hired it explains the base cost: you, a small founding crew, an office and tools, even before your first hire.
- No more nonsense like "2000000% of revenue" while you have no revenue: revenue percentages only show once you earn something.
- (Test fix for auto-renew: a rival could recall the test title mid-run.)

### Tidier licensing screen
- "Refresh listings" and "More listings" are now two equal tiles with the price underneath, and the long explanation is a short status line.
- The licensing manager hire card now describes the shopping styles instead of the old manual controls.

### Localize a whole market in one tap
- "Choose titles to subtitle / dub" opens a list with every eligible title ticked; untick the ones you want to skip and the price updates.
- Each launched country's page has a "Localize for <country>" card: subtitle every title in the local language, dub your top 20 (best fit for that market first), or dub everything. Prices are shown up front; titles already in that language or already localized are skipped.

### Renewal styles: only absurd renewals interrupt you (save v26)
- "Always auto-renew" is now an Auto-renew style: Off, Careful, Standard (new games start here) or Generous.
- With a style on, every license 13 weeks from expiry renews for 2 years by itself, as long as the price is reasonable: no more per year than 1.0x / 1.3x / 2.0x what you paid, under 2% / 5% / 12% of your cash, and leaving 4 weeks of costs in the bank.
- The sim only stops (at 12, 4 and 1 week left) for licenses your style refused, and the renewal sheet and pause panel say why (e.g. "price jumped to 2.4x what you paid per year").

### Better Dashboard charts (save v25)
- The Dashboard chart now keeps your full history (up to 10 years) and shows the Past year or All time on a calendar axis (months), fitted to your data instead of a squashed week axis starting at 0.
- Metrics: Subscribers, Revenue, Profit (green/red weekly bars) and Cash, with a zero line where it matters, the latest value, and the change over the period shown.

### One ad-load control
- Removed the duplicate "Ad load" policy. Ad load is set only with the slider in Company > Business.


## Build 20 (TestFlight, 2026-11-10) - 05b2cf6

### Readable spending chart
- Finances > Spending over time now shows just the last 12 weeks as evenly spaced bars (one per week, labelled W96, W99...), the top 4 cost types plus "Everything else", and no more bars below zero from refunds.

### Licensing manager styles (save v24)
- Pick a style instead of fiddling with numbers: Passive, Moderate, Aggressive or Custom.
- The three presets size the weekly budget to your revenue and cash (5% / 15% / 30% of revenue plus a small slice of cash), always keep a reserve in the bank (12 / 8 / 4 weeks of costs), and stop buying entirely when your runway drops under 26 / 16 / 8 weeks. They can't drain an early-game company.
- Custom keeps every detailed rule (budget, max price, quality, genres, renewals) for when you want full control. A newly hired manager starts on Passive.

### Last-chance expiry stop
- The sim now also stops when a license has 1 week left (in addition to 12 and 4 weeks), so nothing lapses without a final warning.

### Dates and your-company news highlight
- An in-game calendar: week 1 is Monday, Jan 5, 2026, and each turn is a week. Every tab's header shows the date and week number (the Dashboard also shows your company's age in years).
- News items, weekly reports and policy reactions are stamped with the date and week.
- News about your company (your own moves, or any story that names you) is highlighted in pink with a "YOUR COMPANY" tag, and the "You" filter catches them all.

### Play/Pause instead of Next week; the sim stops for anything major
- The Dashboard's main control is now a big Play/Pause button with 1x/2x/4x/8x speed (a small "Step 1 week" stays for when you're paused).
- The sim pauses by itself and shows a red "Paused: needs your attention" panel that stays until you dismiss it or press Resume when: licenses hit 12 or 4 weeks left, a license expires, servers in a region pass 90% or 100% of capacity, servers crash, cash goes negative or runway drops under 8 weeks, a rival declares a price war or pulls one of your shows, or the game ends.

### Expiring licenses can't slip by anymore (save v23)
- When any license crosses 12 weeks left, and again at 4 weeks, auto-advance stops and an "Expiring licenses" sheet opens with every expiring title, a Renew button on each, and Renew all (choose 1-5 years; with limited cash it keeps the cheapest first).
- New "Always auto-renew" switch (in that sheet and at the top of Content > Catalog): every license is renewed for 2 years two weeks before it expires, if you have the cash. No licensing manager needed.
- "Renew all (2 yr)" button on the Expiring soon section in Content.

### Refresh or expand the licensing market (save v22)
- "Refresh listings": pay to swap every offer on the market for a fresh batch right away (price grows with your audience).
- "More listings": a permanent upgrade (3 levels) that shows 6 more offers at a time and refills faster.

### Customers switch both ways
- In every live country, customers now move between you and each rival based on catalog strength, standard-plan price and service quality. A better offer pulls their subscribers to you (up to 0.3% of each rival's customers there per week, more once people know your brand); a worse one sends yours to them (capped at 0.15% a week in total).
- Rival subscriber counts can now fall. The news and weekly report show the biggest swings, and the country sheet tags each rival "Switching to you" or "Losing to them".


## Build 19 (TestFlight, 2026-11-10) - f5a3af3

### CEO toolkit (save v21)
- Negotiate licenses: counter-offer on any listing with your own price, length and exclusivity. Lowballs and famous titles are less likely to be accepted; a refusal stalls talks for 4 weeks and raises the price 5%.
- Studio output deals: pay a weekly fee and a studio delivers a new exclusive 3-year title in your chosen genre every 8 weeks for two years (up to 2 deals; ending early costs 8 weeks of fees).
- Exit a market: shut down in a country (subscribers there lose the service; wind-down cost). You can relaunch later.
- Cancel a production mid-way (money spent is gone).
- Pull a licensed title from the service, or write off an original for a 10% tax benefit (fans don't like it).
- (Test fix: a delivered title ages in the week it arrives.)
- Corporate: rename the company; after the IPO, buy back shares and pay quarterly dividends.

### Project notes
- CLAUDE.md now documents phases 11-15 (realism packs, business, challenges, 50 countries, named employees). No gameplay change.

### Named employees (save v20)
- Departments are staffed by named people. A job board offers six applicants (new ones every 4 weeks), each with a department, a skill of 1-3 stars and an asking salary.
- You set each person's salary. Better pay makes them work better; people paid under 90% of market may quit (shown by name in the weekly report).
- A department's level is its people's combined skill (max 5). Departments stay fixed: no teams to build or assign. Kept deliberately simple: no traits, morale or promotions.

### 20 more countries (50 in total)
- New markets: Portugal, Belgium, Switzerland, Austria, Denmark, Norway, Finland, Czechia, Greece, Romania, Vietnam, Philippines, Malaysia, Pakistan, Taiwan, Peru, Israel, Qatar, Morocco and Ghana. All are on the map and the list, can be your starting market, and have their own size, prices, language and rules (Qatar and Pakistan ban reality shows; Pakistan, Qatar, Malaysia and Vietnam are strict about mature titles).
- Eight new languages for dubbing and subtitles (Danish, Norwegian, Finnish, Czech, Greek, Romanian, Hebrew, Vietnamese).
- The "all markets" goal is now 50 markets. Rivals spread their existing subscribers over all 50 countries.
- Two older tests updated for 50 countries (rival footprint count, week-one milestone news).
- Fixed a test that expected a scandal from a title that had already expired.

### Test and balance fixes
- The opening license market is always fully on sale (no embargo on day one).
- Piracy now scales churn instead of adding to it; exchange rates move at the end of each week so the first week is neutral.
- Regional-territory listings are a bit rarer (25%). Year-3 pacing band for small starter markets lowered to 450K because the new rules are deliberate extra difficulty.

### Build fix
- Renamed a duplicate source filename that stopped the realism packs from compiling. No gameplay change.

### Challenges and advisor (save v19)
- Pick a challenge on the new-game screen: Sandbox, 10M subscribers in 3 years, profit in 2 years, or become #1 within 8 years. Deadlines, a score (audience, cash, time left), and your best score per challenge on this device.
- "What should I do next?" advisor on the Dashboard: urgent warnings first, then expiring titles, new markets worth opening, catalog gaps, blocked titles, piracy hot spots, auctions and offers.

### Realism pack 3: the business side (save v18)
- New Company > Business screen.
- Quarterly earnings every 13 weeks: profit on the books (content spending spread over two years) vs analysts' expectations. Beat or miss moves your investor mood and your valuation.
- Digital services taxes in some countries (new "Digital taxes" cost line) and exchange rates that drift and pull revenue up or down by region.
- Ad load slider: more ads earn more but wear viewers out.
- Product features: kids profiles, offline downloads (strongest in low-income markets), 4K (cancels the later 4K-expectation trend, costs more to stream) and a 3-level recommendation engine.
- Live sports rights: yearly auctions; bid above asking to win more often (you pay only if you win). A year of sport lifts appeal and sign-ups and cuts churn in its region.
- Bundles and partnerships: carrier or rival bundles for a year in one country (more sign-ups, lower revenue per customer).
- Acquisitions: yearly offers to buy a film library (titles yours forever) or a small level 2 studio.
- Rivals can pull good non-exclusive licensed shows back to their own service, with a partial refund.

### Realism pack 2: seasons, release style, stars, awards
- Order the next season of a series (refreshes the same show) or a sequel to a movie (a new title that inherits fans). Returning casts cost 12% more per season already made; quality blends the last release with new luck.
- Release style: binge drop (bigger launch, fades faster) or weekly episodes (smaller launch, stays fresh longer).
- Star talent on originals: rising star or A-list star. Costs more, lifts quality and popularity, and takes a weekly cut of the title's revenue.
- Awards season every year (week 44): your best recent originals can win, boosting popularity and brand trust.

### Realism pack 1: restrictions, territories, piracy, trends (save v17)
- Country content rules: Saudi Arabia, UAE, Egypt and Indonesia ban reality shows; strict countries (also India, Thailand) block mature titles until you pay for a local edit (the edit slightly lowers appeal). Blocked titles don't count toward that country's catalog.
- Regional license territories: about a third of listings only cover one or two regions (cheaper); add worldwide rights later for the price difference.
- Embargoed listings: some rights go on sale a few weeks after they appear (the licensing manager waits).
- Piracy per market: rises with high prices, thin catalogs and low-income markets; costs sign-ups and adds churn. Shown on the country sheet.
- Industry trends over the years (password sharing, ad boom, 4K expectations, streaming fatigue).
- New title traits: mature, controversial (more appeal, occasional scandal that dents brand trust), evergreen (classics that never fully go stale).


## Build 18 (TestFlight, 2026-11-10) - c7fd158

### Random pop-up events removed
- No more random events at all (outages, piracy, strikes, password crackdowns, recessions, viral/merger news). Nothing pops up or forces a choice. An old save's pending alert still settles itself. Server crashes from overloaded capacity are separate and still happen if you let load exceed capacity.

### Expiring titles are hard to miss
- A red "about to expire" card on the Dashboard (always shown, not one of the two advice slots) lists titles with 12 weeks or less left, each with a one-tap Renew.
- The weekly report now warns at 12 weeks as well as 4 weeks.
- Auto-advance pauses when a license reaches 4 weeks left (unless your manager already renewed it).

### Type your numbers
- Licensing manager rules (budget, max price, cash reserve, quality, years, catalog size, renewals) are typed number fields instead of +/- steppers. Values are clamped to sensible limits when you finish typing; dragging the list dismisses the keyboard.


## Build 16-17 (TestFlight, 2026-11-09) - ca74afc

### TestFlight signing cleanup
- The manual TestFlight workflow now revokes old "Created via API" signing certificates before archiving, so it doesn't hit Apple's certificate limit. Certificates you created yourself are never touched. (Runs in a Python virtualenv; the runner blocks system pip.)

### Test fixes
- Fixed two tests (title stats ranking, random-event firing) that CI caught; no gameplay change.

### Catalog depth and title stats (save v16) - 06086cd
- Buy the rights to a licensed title forever (about 10 years of its yearly price); no more expiry or renewals.
- License a title out to another service for 13/26/52/104 weeks for an upfront fee; it returns when the term ends. New "Licensing fees" revenue line.
- Per-title stats: viewers this week, peak, total views, revenue this week and lifetime, fees earned, spend, net return, weeks live, top market. Catalog performance summary and viewers on posters.

### Renewals and sought-after titles (save v15) - 5850d00
- Renew expiring licenses (1-5 years) at a discount unless the title gained popularity. Expiry news at 12 and 4 weeks, advice card, Content tab badge and "Expiring soon" cards.
- Famous "real-life hit" titles: about 2.2x price, bigger audiences, rivals bid harder, ICONIC badge, no renewal discount.
- Licensing manager can auto-renew within a price cap, budget and cash reserve.
- Licensed titles can randomly gain popularity.

### Calmer random events (save v14) - 1189eca
- Events are rarer and milder, never a full-screen pop-up: a red alert card on the Dashboard plus a tab badge. The sim never stops; ignored alerts settle themselves with a mild default after 6 weeks.
- Regulation no longer appears as a random event.

### Release safety - 06ae231
- TestFlight workflow is manual-only (`workflow_dispatch`). Release rule added to CLAUDE.md: no push to `main` or TestFlight upload without explicit permission.


## Earlier work (all on the feature branch)
- Promotions: five temporary campaign types with fatigue and churn hangover (a0dadd4; save v13).
- News covers player moves and net price changes (c10918e).
- Difficulty Easy/Medium/Hard (dcf1015), policies with good/bad reactions and brand trust (6d32ea3, 5cba43e), shares and hostile takeovers, parody title library, gentler regulation (8590a1c).
- News feed, rival dollar prices, Finances screen, licensing manager fixes (cdb4084, 8aa7b11).
- Art overhaul: dark theme, procedural posters, world map, country sheet, bars everywhere (cf7d2c6).
- Tier launches, licensing manager, restart/replay settings (b314ed5, cc75771).
- Bankruptcy limit, 12 realistic rivals (f8bff27); datacenters, cloud, crashes (2d102bc); rival price wars, more start countries (bfdf41a).
- TestFlight setup and fixes, bundle ID `com.nsilano.streamempire` (c7f4ab9 to 4135177); phone install guide (7f2c108).
- Phase 5: employee pay, in-house studios, global price tool (40775c3).
- Phase 4: platforms, CDN, staff departments, charts, app icon, balance passes (30e0ed6 to 317798d).
- Phase 3: originals, dubbing, random events, loans, investors, IPO, goals (7fd80bd).
- Phase 2: 30 countries, unlock rules, rival AI (289f86e, b5fc032).
- Phase 1: models, engine, single-market loop, tests (622e71b).
