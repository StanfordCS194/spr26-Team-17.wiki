# Magic AI Pointer

The Magic AI Pointer is a spatial click-to-edit mode that lets you point at any section of the page and describe a change — without sending the whole page to Claude. This makes targeted edits ~5x cheaper and prevents Claude from accidentally restructuring unrelated sections.

---

## How to use it

1. Open the **Personalize** chat panel (bottom-right, or press `/`)
2. Click the **pointer icon** in the chat panel header to activate magic pointer mode
3. The cursor changes to a crosshair and each section shows a type label (e.g. `TopBar`, `VideoGrid`, `Sidebar`)
4. **Hover** over any section — a highlight ring appears around it
5. **Click** the section — a small edit popover appears anchored to that section
6. Type your instruction and press **Enter** or **Go**
7. Claude applies the change; the popover closes automatically when done
8. Press **Escape** or click outside to dismiss without sending

---

## How it works

- Every section div carries `data-section-id` / `data-section-type` attributes; the controller walks the DOM on hover to find the nearest matching ancestor
- When you submit, the API call includes `focusedSectionId` + `focusedSectionType`, which narrows the Claude tool list to `update_section` + `update_theme` and sends only that section's schema (~5x cheaper)
- State (`magicPointerActive`) lives in `usePageStore`; auto-resets after a successful edit

---

## Key files

| File | Role |
|---|---|
| `components/magic-pointer/MagicPointerController.tsx` | Overlay logic, hover ring, popover, SSE stream |
| `components/site/Site.tsx` | Adds `data-section-id/type` attributes |
| `components/chat/ChatPanel.tsx` | Toggle button |
| `app/api/chat/route.ts` | Accepts focused section, narrows tools |
| `lib/store.tsx` | `magicPointerActive` state |
