# Hi, I'm Nathan 👋

I'm a CS student at Lawrence Tech and a WordPress developer at [Perfect Afternoon](https://perfectafternoon.com), and I run a small web dev shop of my own called Gamache Technology Solutions. Most of my paid work is WordPress and WooCommerce. Outside of that I spend a lot of time on ML research and keeping my homelab alive.

## Web development

This is where I spend most of my hours. I've been at Perfect Afternoon since 2022, an agency that looks after 150+ client sites, and through Gamache Technology Solutions I take on clients of my own, like SJD Taxi, where I replaced a 2015 booking system with a plugin I wrote from scratch.

I build and maintain WooCommerce stores for real businesses, which means the work is less "pretty landing page" and more "why is the cart total wrong when someone adds a bundle with a variable product on sale." A lot of it is debugging: tracking down a dead PayPal script that's killing bundle JS, figuring out why UPS is returning weird shipping rates, fixing template overrides that haven't been updated in four major WooCommerce versions.

The stuff I build from scratch tends to be:

- Custom plugins for specific client workflows (HubSpot sync, dynamic product filters, kit/bundle logic)
- ACF-powered Gutenberg blocks that editors can actually use without breaking the layout
- Performance work: caching, deferred CSS, font loading, cleaning up JS that's blocking render
- Integrations with third-party services (shipping, inventory, CRM, payment)

I care a lot about leaving sites in better shape than I found them. Most WordPress codebases I inherit have years of "temporary" fixes piled up, and part of the job is quietly undoing them without breaking anything in production.

## Machine learning

My senior project is on violence anticipation in streaming video: predicting risk a few seconds before something happens instead of classifying it after the fact. I'm working with the XD-Violence dataset, transformer-based architectures, and custom streaming evaluation metrics, since most benchmarks assume you have the whole clip, which defeats the point. Anticipation is a harder framing than detection, and the evaluation side has been surprisingly interesting.

I also co-authored a paper on process and outcome reward modeling for reasoning in small language models, using a larger teacher model to train 1.5B-parameter reward models. It mostly taught me how finicky reward modeling is and how much variance there is between runs.

What I actually enjoy is the full pipeline: dataset handling, training loops, evaluation design, and thinking about what it takes to run any of this in production with real latency constraints.

## Homelab and systems

I run a few servers for backups, monitoring, and game servers for friends. It's a low-stakes way to practice the infra work I don't get much of in WordPress land: Linux administration, networking, automation, and keeping services up without babysitting them.

## Tech I use

- **Web:** PHP, JavaScript/TypeScript, WordPress, WooCommerce, ACF, Gutenberg, REST APIs, SQL, WP Rocket, Cloudflare
- **ML:** Python, PyTorch, NumPy, Pandas, Transformers, the usual video and data pipeline tools
- **Infra:** Linux, Nginx/Apache, Cloudflare, cron, rsync, and Docker when it earns its place

## What I'm working on improving

- Cleaner architectures without overengineering. It's easy to reach for patterns that don't pay off at the scale I actually work at.
- Getting ML models out of notebooks and into things that run fast and reliably in production.
- Systems fundamentals: networking, observability, and deployments that aren't scary.

## Selected work

- [SJD Taxi booking platform](https://www.nathangamache.com/projects/sjd-taxi/): a custom WordPress booking plugin that replaced a 2015 system
- [Streaming violence anticipation](https://www.nathangamache.com/projects/capstone/): my senior capstone
- [Everything else](https://www.nathangamache.com/projects/)

## Say hi

- Portfolio: [nathangamache.com](https://www.nathangamache.com/)
- LinkedIn: [nathan-p-gamache](https://www.linkedin.com/in/nathan-p-gamache/)
- Email: [nathanpaulgamache@gmail.com](mailto:nathanpaulgamache@gmail.com)
