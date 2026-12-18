# Test: BlueYard website recreation: სესიის შეჯამება
(handover, დაწერილია 2026-12-18 git ისტორიიდან. წყარო: `/opt/projects/knowledge/_src/Test`.)

## 0. პროექტის ბარათი
- **Repo:** `easyvibesuxui-sketch/Test`, ბრენჩი `claude/blueyard-website-recreation-7cbupl` (ბრენჩის HEAD `31be2aa`). ამ ბრენჩზე ჯერ BlueYard გაკეთდა, მერე იგივე ბრენჩი Hadal House-ად გადაკეთდა (იხ. `test-hadal-house.md`).
- **BlueYard-ის commit-ები:** `db98c02`..`1662c7f`, 4 commit: `db98c02`, `80c6fb4`, `0424851` (2026-07-10) და `1662c7f` (2026-11-16). შემდეგ `d076d2c`-მ (2026-11-16) BlueYard-ის `index.html` გადაარქვა `blueyard-slideshow.html`-ად და `video/` → `blueyard-video/`. ამ რენეიმის შემდეგ BlueYard-ის ფაილები აღარ შეცვლილა.
- **სხვა ბრენჩები:** პირველი 3 commit (`db98c02`, `80c6fb4`, `0424851`) Test-ის ყველა ბრენჩის საფუძველშია (telematics, youthful-goodall, ibsu-entrant-landing, figma-mcp-connector, game-landing-doors, quirky-dirac). `claude/quirky-dirac-mbgwuz`-ს BlueYard-ის ნაწილი ამ ბრენჩის იდენტური აქვს.
- **PR:** BlueYard-ისთვის არ არის. Test-ში არის PR #1–#3, მაგრამ მათი head-ები youthful-goodall, ibsu-entrant-landing და figma-mcp-connector ბრენჩებზეა.
- **Live:** https://easyvibesuxui-sketch.github.io/Test/blueyard-slideshow.html (`curl` → 200, სათაური „BlueYard Capital — Design Study“). Pages-ის დადასტურება repo-ში: `.nojekyll` (`fc9e287`, commit-ის ტექსტი: „so GitHub Pages serves the files as-is“). Pages რომელი ბრენჩიდან იშლება, უცნობია (repo-დან არ ჩანს).
- **Stack:** ერთი ფაილი `blueyard-slideshow.html` (HTML + CSS + vanilla JS, ~730 სტრიქონი), raw WebGL shader, 5 Kling ვიდეო (WebM VP9 + MP4 H.264 + JPG poster, ~8 MB). ბიბლიოთეკები და build არ არის.
- **გაშვება:** build არ სჭირდება. სტატიკური სერვერი, მაგ. `python3 -m http.server 8000`, მერე `/blueyard-slideshow.html`. ტესტები არ არის.
- **დიზაინის ასლი:** `/opt/projects/knowledge/artifacts/client-sites/blueyard-design-study` (მხოლოდ მინიშნება; ფაქტები აქედან არ არის აღებული).

## 1. მიზანი
უცნობია; კოდიდან ჩანს, რომ ეს არის BlueYard Capital-ის (ვენჩურული ფონდი) საიტის დიზაინ-სტუდია. Commit `0424851` წერს, რომ ის „blue-yard/website“-ის სტრუქტურას და ქცევას იმეორებს. Footer-ში წერია: „Design study — not affiliated with BlueYard Capital“. ეს კლიენტის შეკვეთა იყო თუ ვარჯიში, უცნობია.

## 2. რა გაკეთდა
სამი მიდგომა, ერთმანეთის მიყოლებით:
- `db98c02`: Blueyard-ის სტილის ერთგვერდიანი საიტი. WebGL fluid gradient ფონი (domain-warped noise), პალიტრა სექციებით იცვლება, მაუსზე რეაგირებს, film grain, reveal-on-scroll ტექსტი, პორტფოლიოს ბადე. ტექსტი ორიგინალურია.
- `80c6fb4`: „space-galaxy“ ვერსია: მანათობელი სფეროები parallax-ით, ვარსკვლავები, მუქი კოსმოსური პალიტრა, ახალი სექციები (manifesto, ოთხი თეზისი, 18 კომპანიის პორტფოლიო, writing, people, newsletter დემო), წერტილოვანი ნავიგაცია, header იმალება სქროლზე.
- `0424851`: ორიგინალი Q&A სლაიდშოუს ზუსტი რეკრეაცია. გვერდი არ სქროლავს. 5 სლაიდი: შესავალი თეზისი და ოთხი „What if...?“ კითხვა პორტფოლიოს კომპანიების wordmark-ებით. Dash-line ნავიგაცია, 10 წამში ავტომატური გადასვლა, ისრები, swipe, dash-ზე დაკლიკება, blur-ზე პაუზა. ფონზე 5 WebGL სცენა: ოკეანის ქაფი, ლურჯი მზე გვირგვინით, თანავარსკვლავედები, შენობის ფასადი, ხალხის ნაკადი.
- `1662c7f`: WebGL სცენები შეიცვალა Kling-ით გაკეთებული 5 ვიდეოთი იმავე თემებზე (ქაფი ზემოდან, ლურჯი მზე, კვანძების თანავარსკვლავედი, ბეტონის ფასადი, მარშირებადი ხალხი). Shader fallback-ად დარჩა.

სლაიდების თემები (კოდიდან): „What if nature became our most powerful technology?“, „What if the internet was reinvented for permissionless innovation?“, „What if software monopolies were untangled — and data set free?“, „What if state and money could be separated?“.

ფაილები ახლა: `blueyard-slideshow.html`, `blueyard-video/blueyard__0..4.{webm,mp4,jpg}`.

## 3. გადაწყვეტილებები
- საბოლოოდ აირჩიეს ორიგინალის ზუსტი გამეორება (`0424851`), ორი თავისუფალი ვერსიის შემდეგ.
- ორიგინალის ტექსტი პერიფრაზირებულია და ორიგინალის ასეტები არ არის გამოყენებული (`0424851`).
- ორიგინალის timing-ები შენარჩუნდა: კითხვა 1s/1s, პასუხები 3s/3s, ფონი 1.2s; Avenir-ით დაწყებული ფონტების სია; მუქი ფენა `#011251`.
- ვიდეო: Kling, თითო კლიპი VP9 WebM + H.264 MP4 + poster. ნედლი ~41 MB შემცირდა ~8 MB-მდე (`1662c7f`).
- კლიპი სლაიდის მთელ ხანგრძლივობაზე იჭიმება: `playbackRate = duration / 11s`, 1.2s crossfade, შემდეგი კლიპი წინასწარ იტვირთება.
- WebGL shader ვიდეოს ქვეშ დარჩა fallback-ად და ჩერდება, როცა ვიდეო ეკრანს ფარავს.
- ბუნდოვან ვიდეოზე ტექსტს რბილი text-shadow დაემატა.
- 2026-11-16-ს ბრენჩი Hadal House-ზე გადავიდა; BlueYard ცალკე ფაილად შეინახეს (`d076d2c`). რატომ, უცნობია.

## 4. ტექნიკური დეტალები
- სლაიდშოუ: `SLIDE_MS = 10000`; კლავიატურა (`keydown`), swipe (`touchstart`/`touchend`), dash-ებზე გადახტომა; `blur`-ზე და `visibilitychange`-ზე პაუზა.
- ვიდეო: პირველი `preload="auto"`, დანარჩენი `preload="metadata"`; `muted playsinline`; წინა კლიპი 1 წამში ჩერდება.
- CSS ცვლადები: `--headerlogoheight 48px`, `--font-stack` („Avenir Next“, „Avenir“, ... system), `--ease cubic-bezier(0.4,0,0.6,1)`; ფონი `#011251`.
- Breakpoint: 700px. `prefers-reduced-motion`-ზე გადასვლები 0.2s-მდე მცირდება (JS-ში `reduceMotion`-იც მოწმდება).
- Shader: hash/noise ფუნქციები, თითო სლაიდზე თავისი სცენა.
- Backend არ არის.

## 5. რა დარჩა
- BlueYard-ის ნაწილი `d076d2c`-ის მერე გაყინულია. შემდეგი ნაბიჯები უცნობია.
- კლიენტის თანხმობა, ბრენდის გამოყენების უფლება და გამოქვეყნების გეგმა უცნობია.
- Avenir-ი არ ჩაიტვირთება; მუშაობს მხოლოდ იქ, სადაც სისტემაშია, დანარჩენზე system ფონტია.
- Pages-ის ძირი (`/Test/`) ახლა Hadal House-ს აჩვენებს. BlueYard მხოლოდ `/blueyard-slideshow.html`-ზეა.

## 6. ტერმინები
BlueYard Capital — ვენჩურული ფონდი, რომლის საიტიც რეკრეირდა. Design study — დიზაინ-სტუდია, არაოფიციალური ასლი. Q&A slideshow — სლაიდები კითხვა-პასუხის ფორმით. Dash-line navigation — ხაზების ნავიგაცია სლაიდებს შორის. Wordmark — კომპანიის სახელი ლოგოდ. Domain-warped noise — shader-ის ტექნიკა, რომელიც ხმაურს თავის თავში ახვევს და სითხის ეფექტს იძლევა. Crossfade — ერთი კადრის მეორეში გადადნობა. Poster — ვიდეოს პირველი კადრი სურათად. Kling — AI ვიდეო/სურათის გენერატორი. WebM VP9 / MP4 H.264 — ვიდეოს ფორმატები (Chrome/Firefox / Safari).
