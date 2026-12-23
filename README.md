# Hi, I am Arvind

I am not a coder by trade. I am based in Singapore and my day job is growing a global restaurant brand in South East Asia. Before that I led the launch of another global brand in India and Indonesia, worked on restaurant operations across Asia Pacific, and spent 8 years in derivatives operations for a global investment bank. I have an MBA and a finance degree.

I am passionate about AI and what it lets someone like me build. Everything below was built with AI, for problems I run into myself. The apps run on the web, iPhone and iPad.

My project repos are private since some of them hold personal data. Happy to add a reviewer as a collaborator on request.

## AssetPane

*One pane. Every asset.*

My main project. AssetPane puts everything I own and everything I follow in one place, then adds the kind of research tools usually found in paid products. It runs entirely on free data sources and is backed by more than 2,500 automated tests.

**Portfolio**
- Stocks, ETFs and crypto tracked lot by lot, with live prices including pre-market and after hours
- Performance against the S&P 500 and Bitcoin, realised gains, and daily portfolio snapshots
- Watchlists, folders, CSV import and a privacy mode that hides every balance

**Following the smart money**
- **Company insiders:** reads SEC filings through the trading day, gives each insider purchase a conviction score out of 100 with its reasons shown, and flags when several insiders buy together
- **US politicians:** tracks disclosed trades, measures each member's record against the S&P 500, and flags trades that overlap with the committees they sit on
- **Funds:** follows 13F filings, estimates what each fund paid for its positions, and has Claude write up what changed
- **Backtests:** tests insider and politician strategies from the day the public could have acted, so the results are realistic
- **Calls on X:** logs stock calls from accounts I follow and scores them against the market

**Research and markets**
- A daily briefing by email, and in-depth research reports on single companies
- Earnings calendar, top movers, news, fundamentals and candlestick charts
- IPO lock-up tracker, where Claude reads the prospectus to find when insiders can start selling

**The rest of my money**
- Spending by category, credit card points, insurance policies and RSUs
- Property values based on actual sales records, and a mortgage tool that works out whether to reprice now or wait

**iPhone app:** a native SwiftUI app with Home Screen and Lock Screen widgets, Siri shortcuts, Face ID lock and a privacy switch in Control Center.

**Runs on:** web and iPhone

**Built with:** Next.js, TypeScript, Supabase, Swift, SwiftUI, Claude

![AssetPane holdings page with a portfolio summary, allocation chart and list of stocks](images/assetpane.png)

*Shown with a sample portfolio.*

## Eärendil

An iPad app that teaches Primary 2 maths and English, based on the Singapore MOE syllabus. The lessons sit inside illustrated mystery stories, starting with a clock tower that has stopped working.

- Each maths idea is built with blocks or coins first, then drawn, then written, then used in a puzzle
- A wrong answer gets a reply to that specific mistake, then a different explanation if the child is still stuck
- A topic only counts as mastered after the child gets it right again on two later days
- There are no streaks or countdowns, and parents get their own section to follow progress

**Runs on:** iPad (native app)

**Built with:** SwiftUI, Bun, Hono, Drizzle, SQLite

<p>
  <img src="images/earendil-town.jpg" width="49%" alt="The town in Eärendil, where a child picks a chapter, the Story House, the Workshop or Bunny Quest">
  <img src="images/earendil-lesson.jpg" width="49%" alt="A maths lesson in Eärendil, building the number 243 with blocks to turn the dials on a locked door">
</p>

*Solving a number turns the dials on the locked door. Background artwork is AI generated.*

## TravelDesk

A travel agent that knows my miles, my hotel points and my family. I say where I want to go in plain words, and it plans the trip with me from the first idea to the day we fly.

- **Cash or miles:** compares fares with KrisFlyer and partner awards, and hotel rates with Marriott Bonvoy points, in one ranked list that says whether the points are worth using and why
- **Where can I go:** searches a whole region for award seats, and suggests from more than 160 destinations by season, school holidays and what suits a family
- **Trip workspace:** chat by text or voice next to a shortlist, day plan, live map and bookings, with places to visit found and pinned as we talk
- **Keeps watch:** checks saved flights and hotels in the background and alerts me when the price drops
- **Looks after booked trips:** pulls bookings from Gmail, adds them to my calendar, reminds me to check in, warns about passports and tells me if an award seat opens on a flight I have already booked
- **Points advisor:** works out the best use of my card points and warns me before miles expire

Claude works through about 30 custom tools I built for it (MCP), backed by more than 2,500 automated tests.

**Runs on:** web, and installs as an app

**Built with:** Next.js, TypeScript, SQLite, MCP, MapLibre, Claude

![A TravelDesk trip to Tokyo with the planning chat beside a map of the first day's stops](images/traveldesk.jpg)

*Shown with a made-up trip. Header photo by [Morio](https://commons.wikimedia.org/wiki/File:Skyscrapers_of_Shinjuku_2009_January.jpg), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Map data from OpenStreetMap.*

## Health Dashboard

My full genome, bloodwork, sleep, blood pressure and body composition in one private dashboard. Most health apps only see one of these. This one brings them together and explains them in plain words.

- **Genome:** starts from about 5 million DNA variants, finds the rare ones around known disease genes and scores them with AlphaGenome, Google DeepMind's DNA model. Results are checked against ClinVar and gnomAD, and cover disease risk, carrier status and how I may respond to medicines
- **Bloodwork:** upload a lab report PDF and Claude reads out the markers for me to confirm, then tracks them over time
- **Daily data:** Oura Ring and Hume body scale sync every day, and OMRON blood pressure readings arrive on their own through Apple Health
- **History:** years of Apple Watch and iPhone data imported from Apple Health
- **Briefing:** ranks what has changed in my sleep, activity, bloodwork and body composition, and what needs attention

Every genome result shows how strong the evidence is, so a model's prediction is never mistaken for a medical finding. It runs only on my own machine.

**Runs on:** web

**Built with:** Next.js, TypeScript, Python, Supabase, AlphaGenome, Claude

## Scribe

I record a meeting, and a few minutes after the transcript is ready a typeset PDF brief lands in my inbox, already filed in the right folder. No copying, no prompting and no notes to tidy up.

- **It checks its own work:** a second AI pass audits every decision, action and discussion point against the transcript, and drops anything it cannot support
- **It remembers:** earlier meetings with the same people are pulled in, so it can report whether an open item was resolved, moved forward or stalled
- **It fixes misheard words:** names and terms are corrected, but only where the new word sounds like what was heard, so company jargon stays as it was said
- **Ask and search:** search every meeting, or ask a question of one and get an answer backed by quotes from the transcript
- **Works from raw audio too:** it can transcribe, separate speakers and recognise voices it has heard before, all on my own Mac

If it does not trust a transcript, the brief says so at the top.

**Runs on:** web, with briefs sent by email

**Built with:** Next.js, TypeScript, Python, SQLite, whisper.cpp, pyannote, Claude

## PodcastIQ

Hours of investment podcasts turned into a ranked list of ideas. It watches the shows I follow, transcribes new episodes and pulls out every stock pick, sector view and macro call.

- **Structured ideas:** each one records who said it, buy or sell, how strong their conviction was, the time horizon, any price target, the risks and a direct quote
- **Signals board:** scores each stock by how many different shows and speakers are talking about it and how strongly they agree, then sorts it into buy, hold or sell
- **People tracking:** follow an investor by name, and it finds their guest appearances across Apple Podcasts, Podcast Index and YouTube, then brings an episode in for analysis
- **Ask the archive:** ask a question in plain English and get an answer drawn only from the transcripts, with the show and episode cited

It uses YouTube captions when they exist and transcribes locally when they do not.

**Runs on:** web

**Built with:** Next.js, TypeScript, SQLite with full text search, whisper.cpp, Claude
