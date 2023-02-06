# Scope (Pre-Project)

## Already accomplished during Iteration 1 (Project Make 2)
- Tried out Ganache as Ethereum testenv provider
- Added support for Arweave and tried out saving into a blockweave
- Added a client leveraging TypeScript, React and Tailwind
- Added a server leveraging PostgreSQL, Express, Node, Arweave
- Basic DB for proposals, votes, proposal versioning, flags, user authentication
- Basic API for proposals, flags, user authentication
- Basic Frontend for proposals, proposal creation and voting as well as stubs for profile, funding and funded project overview

## Scope for Iteration 2 (Project Launch)

### Technical Setup
- Port the Client/Server architecture to Next.js
- local
  - ethereum Testchain
  - database with migrations (dockerized)
  - Arweave Testchain if necessary (or 10€ in Arweave)

### Platform for one fictual dOrg

Landing Page
- Funnel Main Page (if signed out)
  - Sign Up (Using a Wallet / Help setting up a wallet)
  - Sign In (via existing Wallet)
  - Interesting/Current projects
- Town Square (if signed in)
  - Current Votings in session
  - Current Proposals
  - Recent Flags for personal proposals

User
- User Auth Management
  - Auth for Client
  - Proof of Personhood*
  - API/Wallet interface
- User profile settings*
  - Profile Picture
  - Bio
  - Display Name
  - Deletion

Proposal
- saved on arweave including a way to access the arweave proposal
- editing of proposals
  - versioning of proposals on edit
- flagging of proposals
  - flag review*
    - users can vote-out proposals which are flagged if a sufficient amount of users agree
	
Voting
- a way to start voting rounds 
  - Time-bound (fixed-length) & phased
- smart contract to handle trustless voting
- a way to end voting
  - time/percentage of users

Funding*
- start funding round
- smart contract for funding

### Documentation
- For End User (in App)
- For Developer (Docs)
- Defined USP
- Click-Dummy of FULL workflow including fully out of scope future options*
~~~
* = scope extra, might not be reached
~~~


***


# Scope (post Project)

## Abstract
A platform for a single DAO in which users can reach consensus via Quadratic Voting.
User have the ability to submit proposals and allocate votes towards existing ones by spending a fixed amount of "Credits" which are allocated to each user each Voting Cycle.

A _Voting Cycle_ bundles multiple proposals together and has 2 active phases which periodically cycle based on customisable inputs: 
1. _Collecting Proposals_: This phase is automatically triggered when a new proposal is submitted with the absence of an active cycle. It enables proposal submissions from authenticated users. The length of this phase is extended until a minimum threshold of proposal is reached.
2. _Active voting_: Proposal submissions are disabled and users are allowed to cast votes towards all proposals within the current cycle. 

The proposal threshold, the voting & proposing period lengths are customisable by the user & updatable after deployment.

Check our [FAQ](https://github.com/Jasaka/Cacao-DAO/wiki/FAQ-Quadratic-Voting) for further information on Quadratic Voting.

## Technical Setup
- Client/Server built with Next.js
- Dockerized:
  - Hardhat local development network
  - database with migrations
  - Arweave

For further details check the documentation on the Dev Environment.

***

# Next Steps
Optimise smart contract **fees**:
 - Bundle all votes cast by single/multiple user(s) into a single transaction
 - Migrate smart contract on a sidechain or a Layer 2 scaling solution

**DAO 2.0**
 - Integrate a fail-safe mode to defend against cyberattacks and prevent funds from leaking
 - Integrate a treasury to manage community funds
 - Create a modular DAO architecture
 - Allow users to create subdivisions within the DAO with custom governance modules & management processes

Create an **Ecosystem** for DAOs
 - Allow users to create blueprints for different use-cases for DAOs (+ integrate into a community marketplace)
 - Integrate grant pools and enable crowdfunding of DAOs with Quadratic Funding
 - Integrate a marketplace for DAOs to find talent & contributors
 - Integrate collective sensemaking modules

**User Quantification**
 - KYC for regulatory compliance
 - Identity authentication: enable one-person-one-vote & sybil-resistance
 - Generate context-driven believability-weighted voting (reputation, domain-expertise, loyalty)
 - Feedback tool & self-assessment
 - Enable Matchmaking: user -> user for team building & user -> DAO/Bounty/Job

**Misc**
- Further decentralisation of dApp
- Enable login for **multiple DAOs**
- Allow multiple cycles to be run in parallel
- Enables the bundling of proposals based on aspects like responsibility, domain, team, topic, etc.

***
# Reflection

## Anthony

## Chris

Im Rückblick auf unsere 8 Wochen Project Launch für CacaoDAO bin ich sehr zufrieden mit unserem erreichten Fortschritt. Es gibt trotzdem verschiedene Erkenntnisse, die aus dem Nachhinein unsere Arbeitsweise verbessert hätten und die hoffentlich für zukünftige Arbeiten hilfreich sein werden. Im Folgenden möchte ich näher auf diese Punkte eingehen:

- Die Recherche über zu verwendende Ressourcen dauerte oft deutlich länger als erwartet. Diese Erfahrung haben wir im Rahmen unseres Projektes mehrfach machen müssen. Gründe hierfür waren zum Beispiel die Neuheit des Blockchain-Feldes, in dem wir uns bewegten, die dazu führte, dass bisher es einerseits wenige Standards und Erfahrungen existieren, auf die wir zurückgreifen hätten können, und dass andererseits Dokumentationen oft schwer zugänglich gestaltet waren. Beim nächsten Mal sollten wir deutlich mehr Zeit für solche Recherchen einplanen oder versuchen, schnellere Entscheidungen zu treffen (allerdings müssten wir dabei in Kauf nehmen, dass wir diese später gegebenenfalls wieder revidieren müssen). Dies würde dazu führen, dass unser Zeitplan nicht allzu oft wieder verworfen werden muss, was in diesem Falle oft zu Frustrationen geführt hatte.

- Oftmals sind wir im Team in Diskussionen abgeschweift, die zu weit weg vom eigentlichen Thema führten. Grund hierfür ist ebenfalls die Neuheit des Feldes, die oft zu sehr interessanten Gesprächen führt, die uns letztendlich konkret für unser Projekt nicht direkt weitergebracht haben. Im Nachhinein wäre es hierfür sicher sinnvoll gewesen, einem Mitglied die Rolle als Moderator zuzuschreiben, das dann dafür zuständig ist, die Gespräche im Rahmen zu halten und somit Zeit zu sparen.

- Gemeinsam an der Hochschule zu arbeiten funktioniert deutlich besser, als alleine von Zuhause. Jedoch sollten wir nächstes Mal gleichzeitig darauf achten, die Mittagspausen nicht zu oft zu stark ausufern und uns weniger durch Kommilitonen ablenken zu lassen. Auch hier hätte eine Rollen-Zuweisung - wie die zuvor beschriebene Moderator-Rolle - hilfreich sein können. 

- Wir hätten stellenweise besser und häufiger absprechen können, wie genau wir einzeln bzw. in Subteams fortfahren, damit unsere Arbeit insgesamt besser synchronisiert abgelaufen wäre. Es gab Phasen, nach welchen wir bemerkt haben, dass wir uns nicht zwangsläufig auf dem gleichen Stand befunden hatten, woraufhin wir erstmal wieder Gespräche führen mussten, um unser Verständnis anzugleichen.

- Vor allem in den ersten vier Wochen von Project Launch hätten wir stärker darauf achten müssen, Pünktlichkeit für unsere Treffen einzuhalten. Meiner Auffassung nach haben wir uns gegenseitig teils negativ beeinflusst, da jeder mal mehr oder weniger spät ankam, was die Motivation zur Pünktlichkeit der anderen nicht unbedingt positiv beeinflusst hatte. Zum Glück konnten wir diesen Aspekt nach einem gemeinsamen Gespräch bereits in der zweiten Hälfte deutlich verbessern.

- Mechanismen zu entwickeln, die “ohne Aufsicht” über Smart Contracts funktionieren sollen, ist eine relativ schwere Angelegenheit. Ein gutes Beispiel hierfür war das von uns angestrebte Flagging von Proposals. Wir haben oft und lange durchgesprochen, wie man diesen Mechanismus so gestalten kann, dass er nicht von Nutzern zu eigenen Zwecken mißbraucht werden kann, gleichzeitig aber auch nicht durch uns als Verwalter überprüft werden muss. Jedoch hat eine vorgeschlagene Lösung für solche Mechanismen meistens wiederum andere Schwachstellen eröffnet, die durch weitere Lösungen hätten behoben werden müssen. Gespräche im Team darüber waren hierbei äußerst sinnvoll, da wir gegenseitig die Schwachstellen in unseren Vorschlägen entdecken und somit zu besseren und sichereren Ergebnissen gelangen konnten.

## Jan

## Michel
### Ersten vier Wochen:
Rückblickend auf die letzten vier Wochen im Project Launch kann ich sagen, dass ich nicht so schnell vorangekommen bin, wie ich es gerne hätte und mir manchmal eine grobe Arbeitsstruktur gefehlt hat, die mir dabei geholfen hätte. Dies ist besonders auf die im Folgenden aufgeführten Punkte zurückzuführen. <br>
Eines, der meiner Meinung nach größten Mankos war, dass mir das Big Picture des angestrebten und realisierbaren Endprodukts an einigen Stellen gefehlt hat bzw. es für mich durch zwischenzeitliche Änderungen, und das insgesamt sehr große Konzept nicht immer gut greifbar war. Die Fragen, worauf wir uns beim Endprodukt beschränken, was es beinhaltet und was nicht und für wen genau wir es machen, waren für mich nicht immer beantwortet und hat dazu geführt, dass der Fokus oftmals verloren und die Arbeit nur sehr stockend voranging. <br>
Ich hatte das Gefühl, dass dies zum Teil auch das unpünktliche Erscheinen von allen Seiten (mich eingeschlossen) gefördert hat, da das Ziel im Augenwinkel gefehlt hat, bei dem jeder wusste, was zu tun ist, um es zu erreichen. <br>
Darüber hinaus haben wir/ ich uns dadurch öfter als sinnvoll durch andere Diskussionen abgelenkt, die zwar thematisch passend und verwandt sind, jedoch in dem Umfang nicht zum Arbeitsfortschritt beigetragen haben. Die Motivation für die Arbeit hat dadurch manchmal gefehlt, was nicht daran gelegen hat, dass man nicht arbeiten wollte, sondern weil der Prozess langwierig und unkoordiniert wirkte. Ich hatte neben meiner Arbeit insgesamt nicht immer das Gefühl, dass das Projekt Fortschritte macht, was damit auch noch einmal mehr dazu beigetragen hat, dass die eigene Arbeitsmotivation gedämpft wurde. <br>
Grundsätzlich kann man dennoch sagen, dass wir uns menschlich sehr gut verstehen, was die Zusammenarbeit begünstigt hat. <br>
Die interne Struktur der Arbeitsschritte und -verteilung wurde hingegen der groben, von mir wahrgenommenen Strukturen sehr gut organisiert. <br>
In anderen Projekten nehme ich oft die Rolle des Organisators ein, der das Projekt koordiniert. In diesem Projekt war dies nicht der Fall und ich habe mich in dem Punkt etwas zurückgehalten, da es von Anthony und Christian initiiert wurde. Manchmal fällt es mir schwer, mich aus dieser Rolle zu ziehen. Bei diesem Projekt war es aber so, dass ich, wie zuvor erwähnt, nicht immer 100% den Überblick hatte über alles, was im MVP implementiert werden soll und was nicht. Dies hat es mir erleichtert, von dieser Rolle Abstand zu nehmen, auch wenn ich mir hin und wieder gewünscht hätte, dabei mehr meiner persönlichen Antriebskraft miteinzubringen. Besonders dann, wenn ich das Gefühl hatte, dass wir gerade ins Leere laufen, Arbeit umsonst machen oder der Umfang ungeeignet ist für das gewünschte Ergebnis. <br>
Für die Zukunft sollte es mich in meiner Arbeitsweise, meinem Arbeitsgefühl und in meinem Arbeitsfortschritt deutlich unterstützen, wenn ein klarer Umriss existiert, welcher das Endprodukt und seine Features darstellt. So verschwindet das Gefühl, dass man ein ganzes Land aufbauen muss, wenn es am Ende aber doch „nur“ eine Stadt ist.

### Zweiten vier Wochen:
Die zweiten vier Wochen des Projektes verliefen meinem Gefühl nach anders als die ersten vier. Wir arbeiteten produktiver, zielgerichteter und koordinierter. <br>
Es herrschte (für mich) ein klareres Bild davon, wer wann an welcher Aufgabe arbeitet und wie die Arbeitsfortschritte sind. Dies führe ich darauf zurück, dass wir der Endabgabe und damit dem Endziel immer näherkamen aber ganz besonders darauf, dass wir unsere Vision des Endproduktes immer weiter verschärfen konnten. Uns wurde deutlicher, für wen genau wir unser Produkt entwickeln und welche Features aus der Gesamtvision für unser MVP wirklich relevant sind. <br>
Förderlich für mich bei der Erstellung unterschiedlicher Marketing-Formate war, dass ich meinen Fokus, mit der Erstellung von Personas im vorherigen Kurs „Entrepreneurial Marketing“, verschärft auf einzelne Zielgruppen legen konnte. Es verschwand das Gefühl im Trüben zu fischen und ein möglichst breites Produkt entwickeln zu müssen, um möglichst viele noch undefinierte Zielgruppen abzudecken. <br>
Interessant fände ich die Klärung der Frage, wie man bei zukünftigen Projekten effizienter arbeiten kann, vor allem in der Anfangsphase wo das Konzept meist noch nicht ausdefiniert oder auf das zunächst nötigste reduziert wurde. <br>
Rückblickend kann ich sagen, dass ich stolz auf das Endprodukt bin und mich die Projektarbeit persönlich weitergebracht hat. Wir haben uns viel mit ethischen Fragestellungen und Kosten-Nutzen-Abschätzungen auseinandergesetzt, da uns immer wichtig war, dass unser Produkt einen gesellschaftlichen Nutzen hat und wir nichts entwickeln, was lediglich eine Erweiterung vorhandener Lösungen darstellt.