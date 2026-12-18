# NWC Applications [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/getAlby/awesome-nwc)

<a href="https://nwc.dev/"><img align="center" src="https://github.com/getAlby/awesome-nwc/blob/master/nwc_logo.png" alt="awesome-nwc" title="awesome-nwc" width="600" /></a>

Curated list of awesome projects implemeting [Nostr Wallet Connect (NWC)](https://nwc.dev).

Any comments, suggestions? [Let us know](https://github.com/getAlby/awesome-nwc/issues)! We love PRs :) 

[![Discord](https://img.shields.io/badge/Join_us-d?style=social&logo=discord)](https://discord.nwc.dev/)
[![X](https://img.shields.io/badge/Follow-d?style=social&logo=X)](https://twitter.com/nwc_dev)
[![Star](https://img.shields.io/badge/Follow_this_awesome_list-f?style=social&logo=riseup&logoColor=yellow)](https://github.com/getAlby/awesome-nwc)

## What is NWC?
NWC is an open protocol to be implemented by bitcoin lightning wallets and any app to add bitcoin payment functionality.
Users connect wallets instantly – no Nostr account required. Apps orchestrate payments between these wallets without ever touching funds. 

#### Learn More
- [nwc.dev](https://nwc.dev)
- [nwc.wtf](https://nwc.wtf/en/)
- [NIP-47](https://github.com/nostr-protocol/nips/blob/master/47.md)
- [NWC interoperability tracker](https://github.com/nostrability/nostrability/issues/77)
- [BitcoinApps.info](https://bitcoinapps.info/)

## Content
- ⚡ [NWC Wallets](https://github.com/getAlby/awesome-nwc#nwc-wallets)
- 📱 [Apps](https://github.com/getAlby/awesome-nwc#apps)
- 🔧 [Hardware](https://github.com/getAlby/awesome-nwc#hardware)
- 👥 [Communities Using NWC](https://github.com/getAlby/awesome-nwc#communities-using-nwc)
- 🛠️ [Developer Tools & Libraries for Apps](https://github.com/getAlby/awesome-nwc#nwc-developer-tools--libraries)
- 🔊 [Relays](https://github.com/getAlby/awesome-nwc#relays)
- 🧩 [Protocols](https://github.com/getAlby/awesome-nwc#protocols)
- 🤝 [Contributing](https://github.com/getAlby/awesome-nwc#contributing)


## NWC Wallets
- [Alby Hub](https://albyhub.com/) - Self-custodial lightning node with wallet and most seamless NWC service
- [allod](https://allod.me/) - LDK-server wallet with full NWC support and zero third party dependencies for operating.
- [Bankify](https://supertestnet.github.io/bankify/) - Turn any cashu mint into a lightning wallet with NWC support
- [Blitz](https://blitzwalletapp.com/) - Self-custodial spark and lighting wallet
- [Buho](https://home.mybuho.de/) - Community-drive custodial web wallet for individuals and buisnesses
- [Cashu.me](https://wallet.cashu.me/) - ecash-based Cashu PWA wallet 
- [Coinos](https://coinos.io/) - Free custodial web wallet and payment page
- [Electrum](https://electrum.org/) - Legendary on-chain and lightning wallet
- [Flash Wallet](https://paywithflash.com/wallet/) - Self-custodial wallet built on Breez SDK
- [Lightning Control Center](https://github.com/lioranecho-cpu/lightning-control-center) - Self-hosted LND node dashboard with NWC connections for apps (Pro tier)
- [LNbits](https://lnbits.com/) - Powerful suite of bitcoin tools that has Nostr Wallet Connect plugin
- [LNCurl](https://lncurl.lol/) - Agent-first custodial NWC wallet provider - create wallets with a single CURL command.
- [LN Node](https://doc.nostrassets.com/micronode-early-access) - Innovative service designed to simplify the setup and management of a lightning node
- [Minibits](https://www.minibits.cash/) - ecash wallet with a focus on performance and usability
- [Nutstash](https://www.nutstash.app/) - ecash wallet with experimental NWC connections (works only when app is running in the foreground)
- [Club Orange](https://www.cluborange.org/) - Social app with a custodial wallet
- [Primal Wallet](https://primal.net/) - Custodial wallet integrated with Primal Nostr clients
- [Rizful](https://rizful.com/) - Instant, disposable lightning nodes, optimized for education
- [Sparky Hub](https://sparkyhub.albylabs.com/login) - Experimental Spark wallet that can pay lightning invoices through NWC
- [Zap.land](https://zap.land/) - Open-source example app built on nwc-enclaved wallet to create a lightning wallet with one click
- [Zeus](https://zeusln.com/) - Mobile multi-wallet with embedded node, LNDhub and NWC connections (_from 0.12_)

#### Embedded Operating Systems
Those below support at least one of NWC wallets in their official appstores:
- [CasaOS](https://casaos.io/) - Open-source personal cloud system
- [Raspiblitz](https://raspiblitz.org/) - Bitcoin & lightning fullnode running on a RaspberryPi
- [Start9](https://start9.com/) - Linux-based operating system optimized for running a personal server and bitcoin node
- [Umbrel](https://umbrel.com/) - A beautiful home server OS for self-hosting apps and your bitcoin node
- [Unraid](https://unraid.net/) - Operating system for self-hosted servers and network-attached storage

#### Cloud Hosting of NWC nodes
- [Alby Pro Cloud](https://getalby.com/pricing) - 1-click cloud deployment of Alby Hub that comes with a lightning address
- [Nodana](https://nodana.io/) - 1-click deployment of Alby Hub, LNbits (with NWC) and other services in the cloud
- [Eggstr](https://www.eggstr.com/) - Easy deployment of Nostr & bitcoin apps with own domain

#### Lightning Backends
The following nodes or lightning backends can be used by at least one of the NWC wallets:
- [LDK, LND, Cashu, Phoenixd](https://github.com/getAlby/hub) - Alby Hub currently supports these lightning backends. (Cashu + LDK integrated, LND + Phoenixd remote)
- [LND](https://github.com/benthecarman/nostr-wallet-connect-lnd) - Nostr Wallet Connect for LND nodes
- [CLN](https://github.com/daywalker90/cln-nip47) - NWC plugin for CLN

#### NWC Wallet Services 
The following apps are NWC wallet services with access to the APIs of the wallets they serve and let users create connection strings:
- [Core Lightning NWC Plugin](https://github.com/daywalker90/cln-nip47) - NWC plugin for CLN by daywalker90
- [Core Lightning NWC Plugin](https://github.com/gudnuf/cln_nwc) - NWC plugin for CLN by gudnuf
- [LNbits NWC Service](https://github.com/SamSamskies/lnbits-nwc-service) - Nostr Wallet Connect service using LNbits API (experimental)
- [Strike NWC Service](https://github.com/SamSamskies/strike-nwc-service) - NWC service using Strike API (experimental)

## Apps

#### AI & Automation

- [Agent Wallet NWC Bridge](https://github.com/RTBC-SIA/agent-wallet-nwc-bridge) - Nostr Wallet Connect (NIP-47) bridge that exposes a local MoneyDevKit's Agent Wallet instance as an NWC wallet-service
- [Alby Bitcoin Builder Skill](https://github.com/getAlby/alby-agent-skill/) - Teach your AI agent how to build lightning apps
- [Alby Bitcoin Payments MCP](https://github.com/getAlby/mcp/) - Connect your wallet to your AI agent
- [Alby Bitcoin Payments Skill](https://github.com/getAlby/alby-cli-skill/) - Teach your AI agent how to use a lightning wallet
- [Cascdr](https://cascdr.xyz/) - Build chained workflows of AI apps and API services
- [l402-bridge](https://github.com/lamporun/l402-bridge) - Local proxy that lets any OpenAI-compatible tool pay L402 inference sellers from any NWC wallet, within spending limits
- [Lightning Enable MCP](https://github.com/refined-element/lightning-enable-mcp) - MCP server that lets your AI agent pay for L402 APIs from your wallet, within a daily budget; connects in one click with Nostr Wallet Auth
- [LNFly](https://lnfly.albylabs.com/?ref=blog.getalby.com) - Prototype lightning apps with a single prompt
- [mesh-nwc-wallet](https://github.com/getAlby/mesh-nwc-wallet) - Wallet plugin for [mesh-llm](https://github.com/Mesh-LLM/mesh-llm) to pay for and receive payments for AI inference with any NWC wallet (experimental)
- [n8n-nodes-nwc](https://github.com/matjaz/n8n-nodes-nwc) - Custom n8n nodes for Nostr Wallet Connect (NWC) protocol integration
- [nwc-guard](https://github.com/lamporun/nwc-guard) - Spending firewall between AI agents and your wallet: NWC proxy with payee rules, budgets, rate limits and approval on your phone
- [PaidMCP](https://github.com/getAlby/paidmcp/) - Charge for your MCP Server tool requests
- [Pi 402](https://pi.dev/packages/pi-402) - Pay-per-use AI inference for Pi.dev agent
- [PPQ](https://ppq.ai/) - PayPerQ: No-KYC model provider with NWC auto-topups and AI-friendly API
- [Pull that up, Jamie!](https://www.pullthatupjamie.ai/) - Search engine powered with AI

#### Crowdfunding
 - [Geyser](https://geyser.fund/) - Crowdfunding ideas, projects and product sales, p2p with bitcoin

#### Education
- [Alby Sandbox](https://sandbox.albylabs.com/) - Explore lightning payment scenarios
- [Bitcoin Education Archive](https://bitcoineducation.quest/) - Learn Bitcoin through quests, quizzes, and games, earn sats, and tip other learners using NWC
- [Kanbanstr](https://www.kanbanstr.com/) - Kanban boards over Nostr, with zaps
- [PlebDevs](https://plebdevs.com/) - Online courses on bitcoin & lightning code development
- [Start with Bitcoin](https://www.startwithbitcoin.com/) - Give your AI agents identity, wallet, and autonomous payment capabilities using Lightning Network and Nostr

#### Exchanges
 - [B2B Central](https://b2p-central.com/) - Crypto swap exchange aggregator
 - [Bitcoin Well](https://bitcoinwell.com/) - Bitcoin exchange that sends purchased bitcoin directly to your wallet
 - [Bringin](https://bringin.xyz/) - Sell bitcoin from your wallet directly to IBAN accounts
 - [Mostro](https://mostro.network/) - Non-custodial P2P Bitcoin exchange on lightning network & Nostr
 - [Swapido](https://www.swapido.com/) - Mexican bitcoin exchange with NWC integration 
 - [Wave.space](https://www.wave.space/card) - Live on bitcoin using a debit card with automatic topups powered by NWC

#### Finance, Accounting & Payment Tools
 - [2fiat Topup](https://github.com/rolznz/2fiat-topup) - Topup your no-KYC 2fiat debit card with a couple of taps
 - [Alby Card Topup](https://card.albylabs.com) - Topup your debit card with a couple of taps and live on bitcoin
 - [BitBlik](https://bitblik.app/) - Peer-to-peer, non-custodial app to use Poland's fast payment BLIK system with bitcoin
 - [Bitrequest](https://www.bitrequest.io/) - Non-custodial, privacy-focused app for accepting crypto payments — in-store or online. Create and share cryptocurrency payment requests.
 - [BitcoinLink](https://www.bitcoinlink.app/) - Create URL vouchers to send sats from your wallet
 - [Cashu Redeem](https://redeem.cashu.me/) - Redeem cashu tokens to your NWC wallet
 - [ChapSmart](https://chapsmart.com/) - Tanzania's M-Pesa mobile money system top-up with lightning
 - [Clams](https://clams.tech/) - Dedicated accounting platform for your wallet
  - [Sats Sorter](https://satsorter.com/) - Bitcoin budgeting app
 - [ZapPlanner](https://zapplanner.albylabs.com/) - Send regular payments to your favorite publisher
 - [Zaplit](https://zaplit.mucu.dev/) - Split bills using lightning payments
 - [ZapplePay](https://www.zapplepay.com/) - Smart app to zap from any nostr client & auto-zaps
 - [Zap Tracker](https://zap-tracker.netlify.app/) - Analytics dashboards for lightning insights

#### Games
- [Lightning Tic Tac Toe](https://lntictactoe.com/) - Earn satoshis playing multiplayer tic-tac-toe
- [Satoshi Settlers](https://satoshisettlers.com/) - Settle and develop the blocks of bitcoin on a shared world map
- [Zappy Bird](https://rolznz.github.io/zappy-bird/) - Super fun version of Flappy Bird

#### Live Streaming
- [cheddar.chat](https://cheddar.chat/) - Donation alerts with donation creation reply bot in livechat
- [HiveTalk](https://hivetalk.org/) - Videocalls, messaging and screensharing with Nostr login and zaps
- [Corny Chat](https://cornychat.com/) - Audio & chat rooms with zaps, over Nostr
- [Zap.Stream](https://zap.stream/) - Slick website for live streaming and chat with zaps. Mobile app has 1-tap wallet connect.

#### Long-form Content Publishing
- [Bitcoin Lightning Publisher](https://wordpress.org/plugins/bitcoin-lightning-publisher/) - A Wordpress plugin to accept donations and set paywalls on websites
- [Highlighter](https://highlighter.com/) - Highlighter stands out by offering creators true ownership of their audience
- [YakiHonne](https://yakihonne.com/) - A well-designed decentralized long-form content media platform
- [ZapBook](https://www.zapbook.space/) - A Nostr-native social reading app

#### Merchant & Business Tools
 - [Ambrosia PoS](https://ambrosiapay.com/en/) - A modular, multi-user point-of-sale system for Lightning payments, supporting role-based access and self-hosted NWC/Phoenixd nodes.
 - [Bitinfrashop](https://github.com/NodeDiver/bitinfrashop) - Enable automated monthly subscription payments via NWC for BTCPayServer users
 - [BLFS](https://github.com/MegalithicBTC/BLFS) - Bitcoin Lightning For Shopify
 - [BTCPay Server](https://docs.btcpayserver.org/Nostr/) - Open-source payment processor
 - [BuzzPay PoS](https://github.com/getAlby/pos) - Super simple self-custodial PoS
 - [Flash](https://paywithflash.com/) - Instant & multi-feature lightning payment gateway
 - [LN POS](https://lnpos.online/) - Simple NWC PoS that supports NFC payments
 - [Musqet](https://musqet.tech/) - Securely accept payments in store or online and receive Bitcoin from anywhere in the world
 - [NakaPay](https://www.nakapay.app/) - Bitcoin lightning payment service designed for developers and entrepreneurs
 - [Satoshi's Auction House](https://satoshisauction.house/) - Self-custodial Bitcoin auctions
 - [Take My Sats](https://www.takemysats.com/) - Create your online store and start accepting bitcoin payments instantly
 - [WooCommerce NWC Plugin](https://github.com/getAlby/woocommerce-nwc-plugin) - Accept Bitcoin Lightning payments at your WooCommerce store

#### Messengers & Group Chats
 - [0xChat](https://0xchat.com/) - Chat app built on the Nostr protocol with encrypted group chats
 - [NWC Telegram Paywall](https://github.com/rolznz/nwc-telegram-paywall) - Simple paywall page that hands out 1-time-use invites to a private group
 - [White Noise](https://github.com/parres-hq/whitenoise) - Signal-like secure mesasging app over Nostr

#### Miscellaneous
 - [Blotto](https://lnfly.albylabs.com/api/apps/199/view) - Participate in lightning lottery. Buy lottery tickets and win prizes
 - [Bullish Bulletin](https://bullishbulletin.vercel.app/) - Post a message on a public board
 - [Lightning Invoice Generator](https://ln-invoice-generator.mozharov.me/) - A simple microservice where you can insert your NWC secret and get a unique endpoint for generating invoices on demand on your website
 - [Noogle](https://noogle.lol/) - Nostr search engine powered by Data Vending Machines
 - [Nostrcheck Server](https://nostrcheck.me/) - Comprehensive toolbox for Nostr, with NIP-05 registration, file uploads, gallery, profile management and more
 - [NWC Screensaver](https://github.com/rolznz/nwc-screensaver) - Screensaver that shows incoming payments via NIP-47 notifications
 - [Ricochet](https://github.com/steliosrammos/ricochet) - A full-stack application for creating, managing and browsing promotional campaigns for Nostr notes that reward engagement and conversations
 - [Spring Browser](https://spring.site/) - Purpose-built browser to explore the universe of Nostr apps
 - [Zapper](https://zapper.fun/) - Bulk zap payments, to any Nostr event
 - [Zapstore](https://zapstore.dev) - Open, permissionless app store with zaps
 - [Holoboard](https://holoboard.space) - Promote Nostr notes with sats using NWC, with a paid ranking that fades over time.

#### Music & Podcasts
- [Castamatic](https://castamatic.com/) - iOS Podcasting 2.0 app with searchable transcript, chapters and no accounts
- [Fountain](https://www.fountain.fm/) - Music & Podcasting 2.0 app
- [Wavlake](https://www.wavlake.com/) - Music streaming app with direct contributions to creators

### Shopping
 - [The Bullish Shop](https://www.thebullish.shop/) - Bitcoin fashion and merchandise store

#### Social Media, Short-form Content 
 - [Amethyst](https://github.com/vitorpamplona/amethyst) - Feature-rich Nostr client for Android
 - [Asknostr](https://asknostr.site) - Q&A community site for Nostr protocol
 - [Coracle](https://coracle.social/) - Web client for the Nostr protocol
 - [Damus](https://damus.io/) -  Excellent Nostr client for iOS
 - [Freerse](https://freerse.com/) - Nostr client for Android and iOS
 - [Lume](https://github.com/lumehq/lume/tree/v2.2.3) - Multi-purpose nostr client for Desktop
 - [Lumina](https://lumina.rocks/) - Social media platform for sharing images, built on the Nostr protocol
 - [More Speech](https://github.com/unclebob/more-speech) - A desktop client for the Nostr protocol
 - [Nostr Kiwi](https://nostr.kiwi/) - Place for you to share notes & curate content in communities
 - [noStrudel](https://nostrudel.ninja/) - Platform for notes and streaming over Nostr
 - [Notedeck](https://damus.io/notedeck/) - Desktop Nostr client for power users
 - [Nostur](https://nostur.com/) - Top-notch Nostr client for iOS
 - [Nostter](https://nostter.app/) - Lightweight, elegant client with NWC 
 - [Olas](https://testflight.apple.com/join/2FMVX2yM) - Instagram-like Nostr app for iOS
 - [Primal](https://primal.net/) - Fast and easy Nostr client for web, Android and iOS
 - [Snort](https://snort.social/) - Feature-packed Nostr web client
 - [Stacker News](https://stacker.news/) - Internet communities that let you upvote content and pay you bitcoin
 - [Whereostr](https://wherostr.social/) - Explore where your Nostr friends are located
 - [Wisp](https://wisp.mobile/) - Sleek Android Nostr client
 - [Yana](https://yana.do/) - Yet another Nostr app for Android and iOS
 - [Zap Cooking](https://zap.cooking/) - Food-first Nostr social client for web and Android. Zap recipes with the built-in Spark wallet or any NWC-compatible wallet ([Google Play](https://play.google.com/store/apps/details?id=cooking.zap.app), also on Zapstore)
 - [Zapddit](https://zapddit.com/) - Choose topics to follow and join communities
 - [Zappix](https://zappix.app/feed/global) - Nostr image sharing client
 - [zappr](https://www.usezappr.xyz/) - Nostr social client with an NWC wallet interface and AI assistant for feed summaries and user-approved Lightning payments
 - [Jumble](https://jumble.social/) - Fast Nostr Web client


#### Tipping Bots
 - [ThunderTip](https://github.com/d4rp4t/ThunderTip) - Telegram tipping bot via your own connected wallet
 - [Zap Bot](https://www.makeprisms.com/apps) - Discord tipping bot via your own connected wallet
 - [ZapGram](https://t.me/zap_gram_bot ) - Bitcoin lightning wallet in Telegram

#### Wallet Interfaces
- [Alby Account](https://www.getalby.com) - Web wallet interface and lightning address to NWC wallets with ability to log in with OAuth to many apps (eg. Podcasting 2.0)
- [Alby Browser Extension](https://getalby.com/#extension) - Connect your wallets and surf the web of bitcoin apps
- [Alby CLI](https://github.com/getAlby/cli) - CLI for Nostr Wallet Connect (NIP-47) with lightning tools
- [Alby Go](https://albygo.com/) - The simplest mobile NWC wallet interface. Supports connecting multiple wallets and authorizing connecting apps or websties to the connected NWC wallet
- [allod](https://zapstore.dev/apps/me.allod) - NWC wallet interface for android with all NWC extensions (bolt12, BIP-321, BIP-353) with UnifiedPush support
- [Avocadough](https://avocadough.xyz/) - Open source iOS NWC wallet interface
- [BitBanana](https://bitbanana.app/) - Mobile lightning wallet and node management for Android
- [Bitvora](https://bitvora.com/) - Bitcoin lightning API platform for businesses
- [BuhoGO](https://home.mybuho.de/buhogo) - Open-source wallet for web and Android. Use your NWC wallets next to self-custodial ones, pay contacts and Lightning addresses, and take payments in kiosk mode
- [bullishNWC](https://github.com/thebullishbitcoiner/bullishnwc) - A simple, streamlined PWA to connect to your NWC wallets
- [Brick Wallet](https://github.com/supertestnet/brick-wallet) - A web frontend for NWC
- [LaWallet](https://alpha.lawallet.io/wallet/login) - Create and manage Boltcard payments to your connected NWC wallets
- [Lightning Control Center](https://github.com/lioranecho-cpu/lightning-control-center) - Self-hosted node dashboard with a Treasury interface for connecting external NWC wallets (Pro tier)
- [Nostr Pay](https://github.com/aniketambore/nostr_pay) - Simple Android wallet connecting to your NWC wallet [_not maintained_]
- [Portal App](https://github.com/PortalTechnologiesInc/portal-app) - A mobile identity wallet for secure authentication and payments using the Nostr protocol
- [Sidecar](https://sidecar.top) - Nostr signer that lives in the browser sidebar, with a built-in NWC wallet for zaps, invoices and Podcasting 2.0 boosts
- [Split Rewards](https://www.split-loyalty.com/) - Fully loaded Bitcoin rewards app. Earn sats for spending Bitcoin. Connect to your Alby node.
- [Tides](https://github.com/arbadacarbaYK/Tides) - A zap and NWC enabled Nostr messenger Browser extension for Chromium-based browsers
- [Vortex](https://www.raycast.com/saunter/vortex) - [Raycast](https://www.raycast.com/) extension, the fastest way to use bitcoin on macOS
- [Zeus](https://zeusln.com/) - Mobile multi-wallet with embedded node, LNDhub and NWC connections (_from 0.10_)


## Hardware
 - [BoltCard NWC](https://alpha.lawallet.io/) - Create an open, self-custodial NFC lightning card
 - [BTClock](https://btclock.dev/) - E-paper clock displaying block height, price, median fee and halving countdown
 - [LightningPiggy](https://www.lightningpiggy.com/) - An electronic cash piggy bank for children that accepts bitcoin sent over lightning
 - [Wesatoshis](https://www.wesatoshis.com/) - Hardware wallet with access to RSK DeFi and NWC integration

## VPS / VPN / eSIM
- [LNVPS](https://lnvps.net/) - High-performance VPS powered by Bitcoin. No KYC, no fuss. NWC auto-renewal supported.
- [nadanada](https://nadanada.me/) - No-KYC eSIM, VPN and phone numbers
- [zap.best](https://shop.zap.best/) - Non-KYC mobile data provider

## Communities Using NWC
- [**NWC.dev Discord**](https://discord.nwc.dev/) - Discord channel for developers building apps and wallets with Nostr Wallet Connect
- [Alby Discord](https://discord.getalby.com/) - Users, friends and team of Alby, with NWC as preferred app<>wallet connection protocol
- [Bitcoin Design Discord](https://discord.gg/K7aQ5PErht) - Open source community of Bitcoin designers
- [Dwadzieścia Jeden Telegram](https://t.me/dwadziesciajeden) - Community of Polish bitcoiners
- [Plebnet Discord](https://discord.gg/VJfNn2nby5) - A Bitcoin-centric group dedicated to shaping the future through open source bitcoin and lightning infrastructure.


## NWC Developer Tools & Libraries
These tools and libraries help apps to integrate the NWC protocol and enable in-app payments
- [$prism](https://www.makeprisms.com/) - API for apps to connect to wallet services
- [Alby JS SDK](https://github.com/getAlby/js-sdk?tab=readme-ov-file#nostr-wallet-connect-documentation) - JavaScript SDK for apps to handle NWC connection strings
- [Alby Sandbox](https://sandbox.albylabs.com/) - Explore lightning payment scenarios
- [bark-nwc](https://gitlab.com/ark-bitcoin/labs/bark-nwc) - A Rust daemon that bridges a Bark (Ark / L2 Bitcoin) wallet to any NWC client
- [Bitcoin Connect](https://github.com/getAlby/bitcoin-connect) - Easy to integrate components for web apps that let users connect their lightning wallets with a full payment flow UX
- [Dart NDK](https://pub.dev/packages/ndk) - Nostr Development Kit for Dart/Flutter
- [Dart Package](https://pub.dev/packages/nwc) - A Dart package that simplifies the integration of Nostr Wallet Connect into client applications
- [Flutter Package](https://github.com/kumulynja/nwc_wallet) - A Flutter package that takes care of the wallet service side of the NWC
- [Go NWC](https://github.com/untreu2/go-nwc) - Go NWC Client library by untreu2
- [Go NWC](https://github.com/rolznz/go-nwc) - Go NWC Client library by rolznz
- [Grimoire](https://grimoire.rocks/) - Nostr protocol explorer and developer tool
- [L402 Nginx](https://github.com/DhananjayPurohit/ngx_l402) - L402 authentication module for Nginx enabling lightning monetization for REST APIs
- [Lightning Address Server](https://replit.com/@ReneAaron/NWC-Lightning-Address-Server) - Request lightning invoices from your wallet via NWC
- [NDK](https://github.com/nostr-dev-kit/ndk) - Nostr Development Kit
- [NNostr](https://github.com/Kukks/NNostr/) - A Nostr Relay and Client written in C# with NWC support
- [nostr-core](https://nostr-core.netlify.app/) - Complete Nostr toolkit with 40+ NIPs, NWC wallet client, eCash, BOLT-11, Blossom media, RSS import, and protocol primitives for JavaScript and TypeScript
- [Nostrduino](https://github.com/riccardobl/nostrduino) - NWC for Arduino and ESP32
- [NostrDVM](https://github.com/believethehype/nostrdvm) - Nostr NIP90 framerwork for Data Vending Machines in Python
- [NostrKit](https://github.com/SparrowTek/NostrKit) - Nostr protocol implementation written in Swift with NWC support
- [Nostr PHP NWC](https://github.com/dsbaars/nostr-php-nwc) - Client-side implementation NWC for PHP
- [NWC Enclaved](https://github.com/nostrband/nwc-enclaved/) - Custodial NWC wallet for a Trusted Execution Environment
- [NWC Faucet](https://faucet.nwc.dev/) - NWC Faucet allows you to create test wallets / dummy NWC connections for rapid app development and testing
- [NWC HTTP API](https://guides.getalby.com/developer-guide/v/nostr-wallet-connect-api/building-lightning-apps/communicating-payment-requests) - HTTP API to communicate NWC payment requests without the need of websockets
- [NWC Playground](https://nwc-playground.vercel.app/) - Connect and test Nostr Wallet Connect commands
- [nwc-ruby](https://github.com/MegalithicBTC/nwc-ruby) - Ruby library for integrating Nostr Wallet Connect into apps and services
- [nwcjs](https://github.com/supertestnet/nwcjs) - Vanilla Javascript library
- [NWC Tester (Simple)](https://getalby.github.io/nwc-tester/) - Test NWC Connection Secrets
- [NWC Tester (Advanced)](https://supertestnet.github.io/nwc_tester/) - Check NWC Connection Secrets' permissions, perform events
- [NWC Tester (With Notification Support)](https://rizful.com/nwc_tester) - Test notifications for a NWC URI
- [OpenReceive](https://openreceive.org/) - Self-hosted, open-source checkout that takes payments directly into your own wallet via a receive-only NWC connection. Libraries for Node (Express, Fastify, Next.js; React, Vue, Svelte, Angular and web-component front ends), Python (Django, FastAPI, Flask), PHP and Laravel, and Ruby on Rails; plugins for WooCommerce, Easy Digital Downloads, Medusa, Vendure, PrestaShop, Odoo, BTCPay Server, Paymenter and FOSSBilling
- [pkgzap](https://pkgzap.albylabs.com/) - Support npm packages used by your project and get tipped for your package
- [Portal SDK](https://github.com/PortalTechnologiesInc/lib) - Nostr-based authentication and payment SDK allowing applications to authenticate users and process payments through Nostr and Lightning Network
- [Python3 library](https://github.com/supertestnet/python_nwc)
- [React Native (Expo)](https://github.com/getAlby/nwc-react-native-expo) - An example of using Alby JS SDK (Nostr Wallet Connect) in a React Native Expo project
- [Rust Nostr](https://github.com/rust-nostr/nostr) - Nostr protocol implementation, SDK and FFI
- [Thor](https://github.com/yfaming/thor) - A lightning address server powered by Rust and NWC, allowing you to receive sats to your own domain without running a node


## Relays
- [Alby NWC Relay](https://guides.getalby.com/developer-guide/nostr-wallet-connect-api/building-nwc-wallet-services/alby-nwc-relay) - NWC relay maintained by Alby
- [NWCLay](https://github.com/dezh-tech/ddsr/tree/main/nwclay) - Nostr relay that opnly accepts NWC events
- [Wallet Relay](https://github.com/bitvora/wallet-relay) - Specialized relay for wallet service providers to process NWC and Cashu Wallet events


## Protocols
Protocols built on top, or interoperable with NWC
- [Bitcoin Deposits](https://deposits.ynniv.com/) - Layer 3 protocol for zero UTXO trust-minimized lightning wallets
- [Cashu Wallet Connect](https://github.com/Origami74/wally/blob/master/SPECIFICATION.md) - Extension to NWC to support Cashu ecash wallets
- [LN Link](https://docs.lnfi.network/lnfi-products/ln-node/ln-link) - Extenstion of NWC for Taproot assets
- [UMA Auth](https://docs.uma.me/uma-auth/introduction) - Extends NWC to simplify the UX of connecting a wallet (using OAuth 2.0), and add cross-currency payments
- [Nostr Wallet Auth](https://github.com/nostr-protocol/nips/pull/851) - Protocol allowing to initiate NWC connections from the app instead of from NWC wallets


## Contributing
We welcome contributions from the community!

To ensure consistency and quality, please take a moment to read through our [CONTRIBUTING guide](./CONTRIBUTING.md) before opening a pull request or submitting an issue.  
It outlines how to structure your contributions, coding style, and other important details.
