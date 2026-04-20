# ABD is Browsing - Browser Home Page Specification

## Project Overview
- **Project Name**: ABD is Browsing
- **Type**: Single-page web application
- **Core Functionality**: A sophisticated neumorphic browser start page with dark/light theme toggle, quick link management with favicon display
- **Target Users**: Personal browser homepage for daily use

## UI/UX Specification

### Layout Structure
- **Container**: Full viewport height, centered content
- **Sections**:
  1. Header: Theme toggle + main title
  2. Quick Links Grid: Favicon icon cards
  3. Add Link Modal: Form to add new links

### Responsive Breakpoints
- Mobile: < 640px (3 columns)
- Tablet: 640px - 1024px (4 columns)
- Desktop: > 1024px (6 columns)

### Visual Design

#### Color Palette
**Light Theme**:
- Background: #E0E5EC
- Surface: #E0E5EC
- Shadow Light: #FFFFFF
- Shadow Dark: #A3B1C6
- Text Primary: #2D3748
- Text Secondary: #718096
- Accent: #6366F1 (indigo)

**Dark Theme**:
- Background: #1A1B26
- Surface: #24283B
- Shadow Light: #2F3347
- Shadow Dark: #0D0E12
- Text Primary: #E0E5EC
- Text Secondary: #A0AEC0
- Accent: #818CF8

#### Typography
- **Font Family**: "Outfit", sans-serif (Google Fonts)
- **Title**: 2.5rem, weight 700
- **Subtitle**: 1rem, weight 400
- **Link Labels**: 0.75rem, weight 500

#### Neumorphic Effects
- **Light Theme Shadow**:
  - Outset: `8px 8px 16px #A3B1C6, -8px -8px 16px #FFFFFF`
  - Inset: `inset 4px 4px 8px #A3B1C6, inset -4px -4px 8px #FFFFFF`
- **Dark Theme Shadow**:
  - Outset: `8px 8px 16px #0D0E12, -8px -8px 16px #2F3347`
  - Inset: `inset 4px 4px 8px #0D0E12, inset -4px -4px 8px #2F3347`

#### Animations
- Theme transition: 0.4s ease
- Card hover: scale(1.05), 0.2s ease
- Modal fade in: 0.3s ease
- Add button pulse animation

### Components

#### 1. Theme Toggle
- Circular button with sun/moon icons
- Neumorphic inset effect
- Smooth rotation on toggle (180deg)

#### 2. Main Title
- "ABD is browsing" centered
- Subtle gradient text effect on accent color
- Animated underline

#### 3. Quick Link Cards
- 80x80px squares
- Rounded corners (20px)
- Favicon centered (32x32)
- Label below favicon
- Neumorphic outset shadow
- Hover: lift effect + accent glow

#### 4. Add Link Button
- Floating action button (bottom right)
- Plus icon
- Pulsing animation
- Neumorphic outset

#### 5. Add Link Modal
- Centered overlay
- Input fields: Title, URL
- Save/Cancel buttons
- Backdrop blur

#### 6. Edit/Delete on Right-click
- Context menu on each card
- Edit: Opens modal with pre-filled data
- Delete: Removes card

## Functionality Specification

### Core Features
1. **Theme Toggle**: Switch between dark/light, persist in localStorage
2. **Quick Links Display**: Show favicon + title from stored links
3. **Add New Link**: Modal form to add URL, auto-fetch favicon from Google Favicon API
4. **Edit Link**: Right-click context menu option
5. **Delete Link**: Right-click context menu option
6. **Drag & Drop Reorder**: Sortable links grid

### User Interactions
- Click theme toggle → switch theme + save preference
- Click "+" button → open add modal
- Enter URL → auto-fetch favicon using `https://www.google.com/s2/favicons?domain={domain}&sz=64`
- Click card → open link in new tab
- Right-click card → show context menu
- Drag card → reorder

### Data Handling
- Store links in localStorage as JSON array: `[{id, title, url, favicon}]`
- Store theme preference in localStorage

### Default Quick Links
- Google: https://google.com
- YouTube: https://youtube.com
- GitHub: https://github.com
- Twitter: https://twitter.com
- Gmail: https://gmail.com

## Acceptance Criteria
1. ✓ Page loads with "ABD is browsing" title visible
2. ✓ Dark/light theme toggle works and persists
3. ✓ Default links display with correct favicons
4. ✓ Can add new link with auto-favicon fetch
5. ✓ Can edit existing link
6. ✓ Can delete link
7. ✓ Neumorphic shadows visible in both themes
8. ✓ Responsive grid layout works
9. ✓ Deployed on Vercel successfully