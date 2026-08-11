# Design System

Source: Document 2 (UI/UX Design System), with the certificate component removed per D-003.

## Philosophy

Calm, trustworthy, distraction-free. Every interaction should reduce anxiety and encourage learning through guided practice.

## Brand personality

Friendly. Accessible. Professional. Educational. Minimal.

## Color palette

| Token | Value |
|---|---|
| Primary | `#22C55E` |
| Primary Dark | `#15803D` |
| Background | `#F8FAFC` |
| Surface | `#FFFFFF` |
| Border | `#E5E7EB` |
| Text Primary | `#111827` |
| Text Secondary | `#6B7280` |
| Success | `#16A34A` |
| Warning | `#F59E0B` |
| Error | `#DC2626` |

Never invent new colors outside this palette.

## Typography

Font: Inter.
H1: 40px Bold. H2: 32px SemiBold. H3: 24px SemiBold. Body: 18px Regular. Caption: 14px.
Minimum font size inside the phone simulator: 18px.
Never change the typography scale.

## Grid & spacing

8px spacing system. Container max width 1440px. Card padding 24px. Section spacing 64px.

## Radius & shadows

Cards: 16px. Buttons: 14px. Phone frame: 32px. Soft shadow only — avoid heavy effects.

## Buttons

Primary: green filled. Secondary: white with green outline. Danger: red. Minimum height 48px — large touch area for seniors.

## Icons

Lucide icons only, used consistently. Pair every important action with an icon and text, not icon alone.

## Navigation

Left sidebar on desktop. Bottom navigation inside the phone simulator. Breadcrumbs for learning modules.

## Dashboard layout

Sidebar + top bar + learning cards + progress widgets + recent activity + accessibility shortcut.

## Phone simulator

Phone shell, status bar, home screen, dock, large app icons, smooth open/close animation, single-task focus per screen.

## Accessibility

High contrast. Keyboard navigation. Screen-reader labels. Touch targets ≥48px. Three languages: English, Hindi, Marathi. Adjustable text size.

## Motion

Animations under 250ms. No distracting effects. Celebrate task completion with subtle success feedback — not a certificate, a toast or badge animation only.

## Component standards

Reusable components: `Button`, `Card`, `ModuleCard`, `PhoneShell`, `AppIcon`, `ProgressBar`, `TaskPanel`, `Dialog`, `Toast`, plus session components `LearnerProfilePicker`, `SessionBanner` (see `SESSION_CONTRACT.md`).

**Not a component in this project: Certificate.** Removed — D-003.

## Responsive rules

Mobile first. Tablet optimized. Desktop dashboard. Phone simulator scales proportionally.

## Rules for every AI agent

Never invent new colors. Never change typography. Reuse existing components. Never redesign a screen another account already shipped. Keep consistency across every module.
