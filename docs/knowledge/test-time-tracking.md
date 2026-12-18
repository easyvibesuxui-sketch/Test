# Syniotec Mobile: Time Tracking (repo Test): handover
(შეჯამება აწყობილია მხოლოდ repo-ს კოდიდან, `syniotec-mobile/README.md`-დან და git ისტორიიდან, 2026-12-18. აღწერილია მხოლოდ Time Tracking-ის სამუშაო, commit `a7a13bd`-დან.)

## 0. პროექტის ბარათი
- **Repo:** `easyvibesuxui-sketch/Test`, ბრენჩი `claude/figma-mcp-connector-fzr3d9` (HEAD `a1b1330`, 2026-08-20). კოდი `syniotec-mobile/` ფოლდერშია.
  - ბრენჩის პირველი 3 commit (`db98c02`, `80c6fb4`, `0424851`, 2026-07-10) BlueYard-ის პროექტიდანაა. მათი ფაილები (root-ის `index.html`, `assets/`) ბრენჩზე ისევ დევს და Time Tracking-ს არ ეხება.
  - Time Tracking-ის commit-ები: `a7a13bd` → `2c2dd60` → `4a48c72` → `3e55c4c` → `a1b1330` (5 commit, ყველა 2026-08-20, Claude).
  - repo-ს სხვა ბრენჩები (blueyard, telematics, ibsu-entrant-landing, game-landing-doors, quirky-dirac, youthful-goodall) სხვა პროექტებისაა.
- **PR:** #3 (head `a1b1330`, ანუ ამ ბრენჩის HEAD). ღიაა თუ დახურული, clone-იდან არ ჩანს: უცნობია. `a1b1330` სხვა ბრენჩში, მათ შორის default ბრენჩში (`claude/blueyard-website-recreation-7cbupl`), არ ჩანს.
- **Live:** უცნობია. ამ ბრენჩზე Pages workflow, `gh-pages` ან CNAME არ არის.
- **დიზაინი:** Figma ფაილი `nGNChppV1Lm9eoEndNzrsN` (*Sam-in-Mobile*), გვერდი „Timetracking David“, node `2084:7356`. დაკავშირებული ასლები სერვერზე: `/opt/projects/knowledge/artifacts/syniotec/syniotec-time-tracking/` და `/opt/projects/knowledge/artifacts/syniotec/syniotec-time-tracking-md/` (აქ მხოლოდ მითითებაა, ფაქტები მათგან არ არის აღებული).
- **Stack:** Vite 6, React 19, TypeScript 5.8, Tailwind CSS v4 (`@tailwindcss/vite`), React Router 7 (`HashRouter`), `vite-plugin-singlefile`. ფონტები: ABC Favorit Expanded Medium (woff2 repo-შია) და Montserrat (Google Fonts).
- **გაშვება:** `cd syniotec-mobile` → `npm install` → `npm run dev` (http://localhost:5173) → `npm run build` (`tsc -b && vite build`, `dist/`). ერთფაილიანი ვერსია: `npm run build:single` → `dist-single/`. ავტომატური ტესტები არ არის.

## 1. მიზანი
უცნობია; კოდიდან ჩანს, რომ ეს არის syniotec-ის მობილური აპის Time Tracking ნაწილის React-ზე აწყობილი ეკრანები Figma-ს გვერდიდან „Timetracking David“. ბრენჩის სახელი და commit-ები აჩვენებს, რომ სამუშაო Figma MCP connector-ით კეთდებოდა (დიზაინის წამოღება Figma-დან კოდში). ეს რეალური აპის კოდია, პროტოტიპი თუ connector-ის ტესტი, repo-დან არ ჩანს.

## 2. რა გაკეთდა
- **11 Figma frame → 10 route** (`src/App.tsx`, HashRouter, ანუ მისამართები `#/working` ფორმისაა):
  - `/` Time Tracking Start (`Home.tsx`) · `/job` დღის დაწყება, სამუშაოს ბრიფინგი (`JobDetail.tsx`) · `/working` სამსახურში (`Working.tsx`) · `/break` შესვენება (`Break.tsx`).
  - `/requests` მოთხოვნები და ისტორია · `/requests/new` ახალი მოთხოვნის ფორმა · `/requests/review` მოთხოვნის განხილვა (Reject / Confirm).
  - `/planning` Planning (დღეების ზოლი და გაშლილი თვე ერთ კომპონენტშია) · `/timesheet` და `/timesheet/month` Timesheet.
- **საერთო კომპონენტები:** `PhoneShell` (440px ჩარჩო, header, უკან ღილაკი), `TabSwitcher`, `Calendar` (9 დღე რიგში, როგორც დიზაინშია), `RequestRow`, `StatusBadge`, `Buttons`, `Surfaces`, `DetailSheet`, `AssignmentCard`, `LabelBar`, `Artwork`, `Logo`, `icons.tsx`.
- **ისტორია:**
  - `a7a13bd` 11 frame-ის აწყობა; იკონები, ლოგო და რუკა ხელით დახატული SVG-ებით, რადგან figma.com-ის asset-ების URL-ები გარემოში დაბლოკილი იყო.
  - `2c2dd60` ABC Favorit Expanded დაემატა woff2-ად; გასწორდა wordmark (წითელი ნიშნის გარეშე), Ongoing ბარათის აგებულება და სამი მდგომარეობის ილუსტრაცია.
  - `4a48c72` 10 ორიგინალი ვექტორი Figma-დან (`use_figma` + `exportAsync({ format: 'SVG_STRING' })`) ჩაანაცვლა ხელით დახატულებს.
  - `3e55c4c` რუკის stand-in Google Maps-ის default ფერებში; `MapPlaceholder` → `DestinationMap` (`src`, `label`).
  - `a1b1330` `npm run build:single`: ერთი HTML ფაილი, ფონტი და SVG-ები data URI-ად, გასაზიარებელი preview-სთვის.

## 3. გადაწყვეტილებები
- Design tokens `src/index.css`-ში Figma-ს ცვლადების ზუსტი სახელებითაა (`get_variable_defs`-ის მიხედვით), რომ შედარება ადვილი იყოს.
- Planning-ის ორი frame და Timesheet-ის ორი frame ერთი ეკრანის დაკეცილი და გაშლილი მდგომარეობაა, ამიტომ თითო წყვილს ერთი კომპონენტი აქვს.
- Figma-ს asset-ები HTTP-ით ვერ ჩამოვიდა (egress policy), ამიტომ ვექტორები ტექსტად წამოვიდა MCP არხით. პატარა UI იკონები (ისრები, კალენდარი, play/pause/stop, plus, pin) inline SVG-ად დარჩა.
- ABC Favorit Dinamo-ს კომერციული ფონტია; README-ს მიხედვით მხოლოდ ამ პროექტის ლიცენზიით არის ჩართული. „The project supplied the title typeface“ (`2c2dd60`); ვინ მოაწოდა, უცნობია.
- ტექსტები, თარიღები და ჩანაწერები frame-ებიდან ზუსტად არის გადატანილი, დიზაინის შეცდომების ჩათვლით („Softweare Asset manager“, „Pennding“, „Brake“). შეგნებულად თუ გასასწორებლად დარჩა, უცნობია.
- `base: './'`, რომ build ნებისმიერი ქვე-მისამართიდან გაიხსნას.

## 4. ტექნიკური დეტალები
- აპი 440px სიგანეზე რენდერდება, მუქ ფონზე ცენტრში (`PhoneShell`).
- Tokens: `--color-eerie-black #151515`, `--color-candy-apple #ff1900`, `--color-amber #fe7d00`, `--color-honey #ffb30f`, `--color-mantis #71c562`, `--color-silver-chalice #a7b0b3`, `--color-cultured #f1f1f1`, `--color-dark-sienna #411817`, `--color-dodger-blue #459af7`, `--color-xanthous #f4b642`, `--color-smoke #fbfbfb`, `--color-snow #fffcfc`. Radius: card 8px, tracker 12px, sheet 40px.
- ტექსტის utility-ები: `title-3`, `title-4`, `title-5`, `body-xs`, `body-s`, `caption-1`, `caption-2` (Figma-ს text style-ებიდან).
- მონაცემები სტატიკურია: `src/data/fixtures.tsx` (2025 წლის სექტემბერ-ოქტომბერი, როგორც frame-ებშია). ტაიმერი არ მუშაობს („4 H and 47m“ ფიქსირებული ტექსტია). ღილაკები მხოლოდ route-ებს შორის გადადის. Backend და API არ არის.
- Figma-დან წამოღებული SVG-ები `src/assets/icons/`-შია; ფაილი → node ცხრილი README-შია (მაგ. `logo-syniotec.svg` = `2:73`, `art-cup.svg` = `2084:8730`).
- `DestinationMap` (`components/DetailSheet.tsx`) ნამდვილ რუკას `src`-ით იღებს: Figma-დან ექსპორტით ან Google Static Maps URL-ით (საჭიროა API key).
- `.gitignore`: `node_modules/`, `dist/`, `dist-single/`, `*.tsbuildinfo`.

## 5. რა დარჩა
- რუკის ნამდვილი tile (node `2084:7658`) არ ჩასმულა: raster ტექსტად ვერ მოდის და 66 KB JPG MCP-ის 20 KB ლიმიტს აჭარბებს. დარჩა stand-in.
- ლოგიკა არ არის: დროის აღრიცხვა, მოთხოვნის გაგზავნა, Reject / Confirm და კალენდრის მონაცემები ცარიელი UI-ია.
- დიზაინის ტიპოები („Softweare“, „Pennding“, „Brake“) კოდში დარჩა.
- PR #3-ის ბედი და deploy უცნობია.
- ავტომატური ტესტები არ არის. Build-ის და ბრაუზერში შემოწმების შედეგები commit-ებში არ წერია.
- BlueYard-ის ფაილები ამავე ბრენჩზე დევს; ცალკე repo-ში ან ბრენჩზე გადატანა არ გაკეთებულა.

## 6. ტერმინები
SAM — Smart Asset Manager, syniotec-ის პროგრამა სამშენებლო კომპანიებისთვის (Figma ფაილის სახელი *Sam-in-Mobile*). Time Tracking — თანამშრომლის სამუშაო დროის აღრიცხვა: დღის დაწყება, პაუზა, დასრულება. Ongoing — მიმდინარე მდგომარეობის ბარათი (დღე იწყება / სამსახურშია / შესვენებაზეა). Request — მოთხოვნა: შვებულება, ავადმყოფობა, სწავლა, ტრენინგი, მშობლის შვებულება და სხვა. Planning — დაგეგმილი სამუშაო დღეები. Timesheet — ნამუშევარი საათების ფურცელი. Figma MCP connector — ხელსაწყო, რომლითაც აგენტი Figma-დან დიზაინს და ცვლადებს კითხულობს. Frame / node — Figma-ს ეკრანი და მისი ელემენტის ID.
