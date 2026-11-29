# TradeLog — Outcomes

- [ ] **Đăng nhập và dữ liệu riêng theo tài khoản** — Ứng dụng hỗ trợ đăng nhập tài khoản người dùng bằng Manus OAuth; mỗi tài khoản chỉ nhìn thấy và thao tác với nhật ký giao dịch của chính mình; giao diện có trạng thái chưa đăng nhập và nút đăng nhập rõ ràng.
- [ ] **Dashboard KPI và Equity Curve** — Dashboard hiển thị Tổng PnL theo $ và %, Win Rate %, Risk/Reward trung bình, Expectancy theo R và Max Drawdown %; có biểu đồ đường cong tài sản theo thời gian phản ánh lịch sử giao dịch; trạng thái rỗng hữu ích khi chưa có lệnh.
- [ ] **Phân tích theo Setup và loại tài sản** — Dashboard có các bảng/biểu đồ so sánh PnL và Win Rate theo từng Setup/Model và theo loại tài sản gồm Cổ phiếu, Crypto, Hàng hóa/Futures.
- [ ] **Trade Entry và tự động tính toán** — Form nhập Symbol, loại tài sản, Long/Short, Entry, Exit, Position Size, Stop Loss, Take Profit, % Risk/Trade, Setup, Link ảnh TradingView Chart và ghi chú/nhật ký cảm xúc; tự động tính $ Risk, Risk/Reward, PnL, kết quả và bội số R như +2R/-1R.
- [ ] **Trade Log Table và bộ lọc** — Danh sách lệnh rõ ràng hỗ trợ tìm kiếm và lọc theo Loại tài sản, Setup, khoảng thời gian và kết quả Thắng/Thua/Hòa; có thao tác xóa và hiển thị liên kết chart/ghi chú.
- [ ] **Import/Export CSV và Excel** — Người dùng có thể xuất toàn bộ dữ liệu giao dịch của mình ra CSV và file Excel-compatible; có thể nhập CSV/TSV/Excel HTML và lưu hàng loạt vào nhật ký.
- [ ] **Responsive dark-mode UI và mã nguồn sạch** — Dark Mode mặc định, responsive tốt trên desktop và điện thoại, cấu trúc React/Express/tRPC/Drizzle rõ ràng, biểu đồ dùng Recharts, route manifest được khai báo và project có thể build/check.

- [ ] New trades may be saved as incomplete drafts with optional fields; users can edit them later from Trade Journal.
- [ ] Incomplete trades, except chart image links and notes, must be excluded from Overview and Analytics performance calculations until all required trade fields are filled.

- [ ] Trading Artistry branding, five-item sidebar navigation, Dashboard, Journal, Trading Performance Analytics, trading information and trusted Links pages are available.
- [ ] Client-side mock/state data keeps the interface immediate without depending on server API calls.
- [x] Account setup supports initial capital, deposit/withdraw actions, immutable cash history, timezone selection and personalized account presets.
- [ ] Trade entry/edit supports Trading Fee / Commission and Swap / Overnight Fee, and calculates Net PnL = Gross PnL - Trading Fee - Swap Fee; win rate, equity curve, R-Multiple and drawdown use Net PnL.
- [ ] Real-time market session ticker shows Sydney, Tokyo, London and New York Open/Closed state, London-New York overlap, and Auto/UTC/Asia/Saigon timezone choices.
- [ ] Light/Dark theme toggle and basic profile settings (name, email, avatar initials and defaults) are available.

- [ ] Main app routing exposes /dashboard, /journal, /trades, /trades/:id, /playbook and /analytics with one shared client-side trade state.
- [ ] Dashboard exposes Net P&L, Win Rate, Profit Factor, Average Win/Loss, Total Trades, Average RRR, Expectancy, Sharpe Ratio, equity range filters, daily PnL calendar and Artistry consistency/risk review surfaces.
- [ ] Daily Journal provides month-grid PnL, selected-day trade details, per-day notes, 1–5 discipline rating and economic-calendar context.
- [ ] Trades and Trade Detail provide tag/asset/date/result/setup filtering, execution chart markers, MAE, MFE, hold duration, expected-vs-realized R and pyramiding tree.
- [ ] Playbook provides VCP and strategy checklist workflows with live checklist compliance and playbook-linked trade metrics.
- [ ] Analytics provides time-of-day, weekday, monthly, tag/setup edge analysis and a historical-edge Kelly-inspired position sizing calculator.

- [ ] Advanced Analytics provides report export actions for PDF/Print and Excel-compatible spreadsheet output using the currently selected account set.
- [ ] Currency settings allow switching USD/EUR/GBP/% and applying a custom starting balance reset for the active account; percentage display uses that balance as its denominator.
- [ ] Account manager supports multiple local accounts, adding an account, selecting an active account, checking multiple accounts for combined stats, and showing per-account trade count and P&L.

- [ ] Navigation includes a new “Công cụ & Sàn giao dịch” item routed to /tools.
- [ ] The Tools page provides a clear category dropdown and two grouped areas: Exchanges & Brokers and chart-analysis tools.
- [ ] Each exchange/tool item shows a compact logo-style icon, name, asset-type description, opens in a new tab, and uses the supplied referral links for FTMO, The5ers, Binance, Bybit, XM and TradingView; official home links are used for OKX, Exness and IC Markets where no referral URL was supplied.

- [ ] New trade entry uses a three-step SEPA wizard: execution inputs with live risk calculation and >8% warning, Trend Template/Base Pattern/Pivot & Market Regime checklist, and a real-time score audit preview.
- [ ] calculateSEPAScore applies the specified 30/30/25/15 weighting, chasing thresholds, 8% risk rule and A+/A/B/C-FOMO grade mapping; saved trades retain score, grade, risk and chasing metrics.
- [ ] SEPA audit fields are represented in the client trade model and PostgreSQL/Supabase Drizzle schema, with migration drizzle-pg/0001_broad_adam_warlock.sql generated for pivot, checklist, pattern, regime, score and audit metrics.

- [x] Currency/account control allows deleting an individual account with confirmation, prevents deleting the final remaining account, and removes only that account's local trades.
- [x] Balance editing uses a pending value plus an explicit confirmation action; confirmed starting capital updates the active account and persists locally.
- [x] The currency/account panel shows total equity across accounts and each account's calculated balance and realised net P&L, while account selection still controls visible analytics.
- [x] The application provides Vietnamese and English language modes, persists the selection, and translates navigation, account controls, filters, dashboard KPI headings, journal labels and core workspace copy using financial terminology.

- [x] Playbook supports creating, editing, deleting and locally persisting custom strategies with a name and one-or-more rules.
- [x] Custom strategies are a shared source for Playbook checklist compliance, Stage 2 Pattern Validation strategy selection, and Performance Analytics setup/edge reporting; renaming a custom strategy updates existing local trade tags.

- [ ] New Trade modal supports dynamic Scale-In and Scale-Out legs under one trade ID, with weighted average entry/exit and total size used for PnL and risk.
- [ ] New Trade modal supports Setup Chart (Before Entry), Exit Chart (After Exit), pasted TradingView URLs and local image upload previews.
- [ ] Net PnL subtracts slippage cost, commission/trading fees and swap/overnight fees; all complete-trade performance calculations use that net result.
- [ ] Daily Journal supports attaching CPI, FOMC, NFP, Earnings Release, GDP and Rate Decision events to a selected date and persists them locally.
- [ ] Performance Analytics includes maximum consecutive losses, winner-vs-loser average holding duration with loss-aversion warning, and planned R:R versus realized R adherence.

- [ ] Theme system provides Dark Mode as the default Obsidian Emerald palette (#050505 canvas, #12141A cards, #1F2430 borders, #F3F4F6/#9CA3AF typography, #22C55E positive, #E11D48 negative).
- [ ] Theme toggle in the navigation bar switches to Light Mode Ocean Coral (#F5F5F7 canvas, #FCFCFD cards, #E5E7EB borders, #1C1C2B/#66667A typography, #1E3A8A positive, #F07C82 negative) and persists the user preference locally.

- [ ] Stage 2 Pattern Validation displays the selected Playbook strategy name and all of its saved rules, while preserving strategy names in specialized English or the user's custom wording.
- [ ] Base Pattern supports built-in options plus user-created patterns; newly saved patterns are persisted locally and available in the next trade-entry form.
- [ ] Vietnamese mode translates modal titles, step labels, descriptions, explanations, validation labels and action buttons; only strategy names and user-authored names remain unchanged.
- [ ] Theme switching is available inside the user/account settings panel and retains the selected Dark/Light preference.
- [ ] The supplied Trading Artistry SVG is used as the sidebar logo, favicon and project branding logo metadata.

- [ ] Vietnamese mode translates the remaining static navigation, dashboard, journal, analytics, playbook, tools, account and trade-entry text through a shared DOM-safe label dictionary while preserving user-authored strategy names.
- [ ] The latest supplied Trading Artistry mountain SVG is used for the in-app logo, favicon and project metadata.

- [x] Supabase Auth supports Google OAuth and Email/Password through a dark Obsidian Emerald login/register modal; unauthenticated users cannot enter the app when Supabase is configured.
- [x] The Sidebar bottom profile area shows the authenticated user's avatar, display name and email, with account settings and Sign Out actions.
- [x] `/settings/profile` allows changing Display Name, Avatar URL, default Risk % and default currency USD/VND/EUR/GBP, with persistence to Supabase Auth metadata and `profiles`.
- [x] Supabase migration creates `profiles`, enables RLS for profiles, and restricts each trader to their own `public.trades` rows through the Supabase-authenticated owner mapping; it must be applied in the Supabase SQL Editor before production data access is enabled.

- [ ] Guest Demo provides a Demo\/Guest button on Auth, starts with clean Swing Trading mock data, shows a warning banner, persists temporary local changes, and clears guest data on logout or tab close.

- [x] Global Filter & Date Range controls are interactive: Filter supports all/win/loss/breakeven/open, Date Range supports ALL/YTD/MONTH/WEEK, and account selection supports multi-account checkboxes. The resulting filtered trade set drives KPI cards, equity curves, calendar PnL, analytics and Trade Log.
- [x] Dashboard and Daily Journal calendar month arrows update current month/year and render the correct days, PnL totals and trade counts for the selected month.
- [x] Dashboard Performance Overview replaces the first eight KPI cards with, in order: Net P&L ($ & %), Expectancy (R), Win Rate with wins/losses/breakevens, Profit Factor, Max Drawdown ($/%/R), Avg Realized R with Planned R:R and Win/Loss R detail, Total Trades with open-count context, and Rule & Setup Edge compliance. Metrics use the globally filtered client-side trade set and selected-account starting capital; a small-sample warning appears below 20 closed trades.

- [x] Settings workspace provides separate General Settings and Accounts & Capital tabs, persists preferences and cash-flow history in localStorage, and synchronizes account balances with client-side trade P&L.

- [x] Settings Tab 2 supports Master/Sub-Accounts, two-step internal transfers, immutable transfer-in/out cash ledger, and soft-delete/restore for sub-accounts.
