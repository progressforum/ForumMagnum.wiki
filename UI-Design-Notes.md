# Scope

- Current consensus is on a new skin - logo, colors, font, icons.
- For mvp, no changes to layout, or small at max.

# Logistics

- Most design related tasks are currently logged in [Linear](https://linear.app/progress-studies/team/PRO/board). They are broken down into bite-size todos for clarity and speed. New tasks and issues will be logged on Github.

# UI Library

- Forum Magnum uses React library called [Material UI](https://mui.com/) (MUI), which is based on Google’s Material Design.
- Most important link is their [Docs](https://mui.com/getting-started/learn/), which includes ia. tutorials, components, customization.
- For mvp, most important is [theming](https://mui.com/customization/theming/) under customization.
- They have a [UI kit for Figma](https://material-ui.com/store/items/figma-react/). Part is free, complete kit is paid.

# Color

- LW seems to be mainly composed of greys and a green accent (subdued).
- For primary color, lusty red - hex: #E54552, hsb: 355, 70, 90, won over kingfisher blue.
    - Two additional derived tints:
    - bright red - hex: #FF4D5B, hsb: 355, 70, 100, and
    - dark red - hex: #CC3D49, hsb: 355, 70, 80, which is used for hyperlink color for better contrast against white background.
    - I experimented with non-white backgrounds for articles but user-embedded images tend to have white backgrounds. Best to leave article background white to maintain decent looks.
- Secondary color is currently cream color - hex: #FFFBF2, hsb: 43, 5, 100. This particular tint is used for the logo when on lusty red background. Subtler tints are used to replace greys used on LW.

# Font

- Current consensus is [Lexend](https://fonts.google.com/specimen/Lexend).
- Initially designed for dyslexia, but it’s great for everyone in terms of readability.
- It’s a beautiful geometric font (in David’s opinion), not dissimilar to Mac’s Avenir / Avenir Next, in principle.
- Aesthetically, it does have a distinct personality. Most visible in numbers.
- It doesn't have italics but i tag works ok.
- The font has a nice informal backstory that you can look up if you’re interested.

# Icons

- MUI by default uses Google Material icons but let’s add some individuality by using a different but still extensive icon library.
- Current consensus are [Hero icons](https://heroicons.com/), outline variant. (Hat tip to Jason Crawford.)
- Use their [React library](https://github.com/tailwindlabs/heroicons#react) or insert individual svgs.

# Logo

- Current consensus is an ascending arrow cut out from a forward looking round table. Cut out is called 'negative space' in design speak. Fancy! The logo mark is simple and bold. To the right is a left-aligned and capitalized ‘Progress Forum’ broken into two lines and written in Lexend Semibold.
- Logo and favicons pack can be found [here](https://progressstudies.slack.com/files/U02GVHR41E2/F031MAGTNDU/progress_forum_-_logo_pack.zip).
- The pack includes 3 folders - whole logo, logo mark only, and favicon pack.
    - Color versions: Full color on transparent background and white background, and cream on red background.
    - Formats: PNGs and SVGs. Wherever possible, use SVG as its resolution doesn't degrade when scaled.
    - Favicon pack includes code for html head.
    - Pack doesn't include a version for print - not applicable.

***

Let me (David) know if something above doesn’t sound or look right, or is missing from this note!