---
name: 小程序开发交付标准
description: Use this skill when creating, fixing, reviewing, or preparing a WeChat Mini Program for development handoff. It turns product/UI requests into native WeChat Mini Program projects that can run in WeChat DevTools, use WXML/WXSS/JavaScript/JSON, keep pages/components/services/mock/utils/assets organized, separate mock data and API services, avoid web-only technologies, and meet engineering handoff quality.
metadata:
  short-description: 微信小程序研发交付标准
---

# 小程序开发交付标准

Use this skill for WeChat Mini Program projects that must be handed to engineers for continued development, not just shown as static prototypes or visual demos.

The leader's AGENTS.md standard is the main baseline. Apply it pragmatically: preserve its hard engineering requirements, but judge delivery by whether the project is runnable, maintainable, and easy for engineers to connect to real APIs.

## Delivery Goal

The output must be a native WeChat Mini Program front-end project:

- Complete project structure.
- Real WXML/WXSS/JS/JSON files.
- Runnable pages and UI, not design notes only.
- Mock data first, with clear API replacement path.
- Clear code organization so engineers can continue implementation.
- UI close to a real product, not a wireframe.

## Severity Levels

Classify issues and decisions using these levels.

**Blocker**

Fix before calling the project deliverable:

- Cannot open or preview in WeChat DevTools.
- Missing required app or page files.
- Uses React, Vue, Next.js, HTML tags, DOM APIs, `window`, `document`, `localStorage`, Tailwind, or browser-only code.
- Navigation, core form submission, or required page flow is broken.
- Real API is wired without user-provided API documentation or explicit request.

**Handoff Risk**

Should be fixed for engineering handoff:

- No `services/` API/request layer.
- Mock data is scattered inside pages instead of centralized.
- Interface-shaped data is not close to future API responses.
- Repeated UI is not extracted when it is clearly shared across multiple pages.
- Styles are inconsistent or heavily duplicated.
- Empty, loading, error, and success states are missing for core flows.
- Project config or route config is unclear.

**Polish**

Improve when time allows:

- More refined visual hierarchy.
- Better component granularity for future reuse.
- More complete design-system docs.
- Minor token, spacing, or animation refinements.

## Required Technology

Use native WeChat Mini Program development:

- WXML for structure.
- WXSS for styles.
- JavaScript for logic.
- JSON for app/page config.
- WeChat DevTools for preview, debugging, and upload validation.

Allowed native components include:

- `view`, `text`, `image`, `button`, `input`, `textarea`, `form`
- `scroll-view`, `swiper`, `navigator`, `picker`
- `checkbox`, `radio`, `icon`, `progress`, `rich-text`

Common allowed APIs include:

- `wx.navigateTo`, `wx.redirectTo`, `wx.switchTab`
- `wx.showToast`, `wx.showModal`
- `wx.request`
- `wx.getStorageSync`, `wx.setStorageSync`
- `wx.login`, `wx.getUserProfile`

## Required Structure

Default to this structure for new projects and repair existing projects toward an equivalent shape:

```text
pages/
components/
services/
utils/
mock/
assets/
app.js
app.json
app.wxss
```

Responsibilities:

- `pages/`: route pages.
- `components/`: reusable UI components.
- `services/`: request wrapper and API methods.
- `utils/`: pure helpers and shared non-request utilities.
- `mock/`: mock data shaped like future API responses.
- `assets/`: images, icons, and static resources.
- `app.js`: global app logic and global data.
- `app.json`: global routes, window, tab bar, and config.
- `app.wxss`: global style primitives and reusable classes.

For existing projects, equivalent names may be acceptable if the separation is clear. If the project is being prepared for handoff, prefer aligning names to the default structure unless it would cause unnecessary churn.

## Page Contract

Every page must include:

- `.wxml`
- `.wxss`
- `.js`
- `.json`

Page implementation rules:

- Use native WXML components, not HTML tags.
- Use `rpx` for mobile responsive sizing.
- Add safe-area handling such as `env(safe-area-inset-bottom)` when fixed bottom content exists.
- Keep primary tap targets at least `88rpx` high or wide.
- Keep page hierarchy clear and not overly complex.
- Put request logic in `services/`, not directly in pages.
- Put mock response data in `mock/`.
- Put repeated global styles in `app.wxss`.
- Use lowercase hyphen naming, such as `knowledge-card`.
- Use clear JS function names and avoid unnecessary abstraction.

## Services And Mock Data

Always make the future API replacement path obvious:

- Create a shared request wrapper, typically `services/request.js`.
- Create API modules by domain, such as `services/plan-api.js`.
- During mock stage, service methods can return mock-backed promises or route through a mock adapter.
- Keep mock data in `mock/` with response-like structures, including status fields, IDs, lists, totals, and nested objects when the real API will likely have them.
- Pages should call service methods instead of importing large mock arrays directly when the data represents server data.

## Components

Extract shared UI when it appears across pages or is likely to evolve:

- Nav bars.
- Step bars.
- Cards.
- Empty states.
- Loading states.
- Error states.
- List rows.
- Tags and badges.
- Bottom action bars.

Do not over-componentize one-off fragments in very small projects. The purpose is engineering handoff clarity, not abstraction for its own sake.

## UI And Design System

Default visual direction:

- WeChat ecosystem native feel.
- Simple, clean, trustworthy, production-ready.
- Card-based layouts.
- Rounded buttons.
- Low-saturation backgrounds.
- Clear information hierarchy.
- Primary actions emphasized with the main color.

Use the project's own brand/design system when provided. If no project-specific design system exists, use the leader's default tokens:

- Primary: `#252525`
- Secondary: `#0EBAFF`
- Primary Light: `#DBEAFE`
- Background: `#F6F8FB`
- Surface: `#FFFFFF`
- Text Primary: `#111827`
- Text Secondary: `#4B5563`
- Text Muted: `#9CA3AF`
- Border: `#E5E7EB`
- Success: `#10B981`
- Warning: `#F59E0B`
- Error: `#EF4444`
- Card Radius: `24rpx`
- Button Radius: `20rpx`
- Input Radius: `16rpx`
- Tag Radius: `999rpx`
- Page Padding: `32rpx`
- Card Padding: `28rpx`
- Section Gap: `32rpx`
- Item Gap: `20rpx`
- Page Title: `40rpx / 600`
- Section Title: `32rpx / 600`
- Body Text: `28rpx / 400`
- Caption Text: `24rpx / 400`
- Tiny Text: `22rpx / 400`

For larger or long-lived projects, create or maintain a lightweight `design-system/` folder. Include only what helps future development:

- `design.md`
- `tokens.json`
- `components.md`
- `layout-rules.md`
- `interaction-rules.md`

Treat these files as recommended for mature handoff, not as blockers for every small project unless the user or project explicitly requires them.

## Forbidden

Do not generate or introduce:

- React, Vue, Next.js, or other web-app framework code.
- HTML tags such as `div` or `span`.
- Browser DOM APIs.
- `window`, `document`, or `localStorage`.
- Tailwind CSS.
- Code that cannot run in WeChat DevTools.
- Random third-party dependencies.
- Real API calls unless the user explicitly provides API documentation or asks to connect real APIs.

## Build Workflow

For a new project:

1. Identify product flow, pages, data needs, and assets.
2. Create the native Mini Program structure.
3. Configure `app.json` routes and window settings.
4. Define tokens in `app.wxss` and optionally `design-system/`.
5. Build reusable components for repeated UI.
6. Put mock response data in `mock/`.
7. Add `services/request.js` and domain API modules.
8. Implement pages with WXML/WXSS/JS/JSON.
9. Cover loading, empty, error, and success states for core flows.
10. Verify delivery gates.

For an existing project:

1. Inspect structure with `find` or `rg --files`.
2. Verify app files and every page's four-file contract.
3. Search for forbidden web syntax and APIs.
4. Check pages/components/services/mock/utils/assets separation.
5. Check route config, navigation, state flow, and core interactions.
6. Check whether mock/API replacement is obvious.
7. Check mobile layout, safe areas, tap targets, and visual consistency.
8. Report or fix by severity: Blocker, Handoff Risk, Polish.

## Verification

Before final delivery, verify as much as the local environment allows:

- `app.json` routes match page files.
- Every page has `.wxml`, `.wxss`, `.js`, `.json`.
- No forbidden web stack/API patterns are present.
- Core navigation paths are implemented.
- Mock data can render.
- Services expose clear API methods.
- Fixed bottom UI accounts for safe area.
- Buttons and inputs are usable on mobile.
- WeChat DevTools opening/preview status is known. If not verified, state that explicitly.

## Final Response Contract

When using this skill, summarize delivery status in practical engineering language:

- What is deliverable now.
- What blockers were fixed or remain.
- What handoff risks were fixed or remain.
- Whether WeChat DevTools preview was verified.

Do not claim full development handoff quality if any blocker remains or if the project has not been run/inspected enough to know.
