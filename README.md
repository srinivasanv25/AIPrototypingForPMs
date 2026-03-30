# AIPrototypingForPMs

# Prototyping Tool: 
Link to Google Stitch: https://stitch.withgoogle.com/?pli=1

# What is the Google Stitch?
AI-powered design tool from Google Labs that generates high-fidelity user interface (UI) screens and functional frontend code (React, Tailwind, HTML) from text prompts or sketches.

# Steps to create interactive PM Prototypes from requirements:
1. Download a sample Fanatics screenshot/mock (e.g., PDP)  
2. Extract the design system for this mock/screenshot and save the design brief for future use.
3. Analyze the attached Fanatics mobile PDP screenshot and extract its design system as a structured natural language description. Cover the following:
_Color Palette — Primary, secondary, accent, background, and text colors with their usage context (e.g. 'red is used exclusively for CTAs and price highlights')
Typography — Font styles, weights, sizes, and hierarchy for headings, body text, labels, and buttons
Component Anatomy — Describe each visible UI component (buttons, badges, size selector, image carousel, CTA bar) including their shape, spacing, and state variations
Layout & Spacing — Margins, padding patterns, content grid, and how elements are stacked vertically on the mobile screen
Visual Language — Overall tone: is it minimal, bold, sporty? Note shadow usage, border radius, divider lines, and iconography style
Output this as a reusable natural language design brief that can be fed directly into a prototyping tool like Google Stitch to accurately recreate or extend this UI without access to the original file.

# 4a. Example Feature: Add ‘Product Ratings’ below the product title and make it a tappable element (similar to Amazon)
Using the Fanatics PDP Design System, recreate the full Fanatics mobile PDP screen with the following precise addition:
Component: Inline Star Rating
- Place a static star rating display (e.g. 4.5 ★) in a single horizontal inline row
- Position it directly below the product title and directly above the 'In Stock' availability indicator — do not reorder or shift any other existing PDP elements
- Style it subtly to blend with the existing PDP layout: use the same font size and weight as secondary body text, render stars in Fanatics red, and keep no additional padding or background fill behind the component
- Do not introduce any new colors, fonts, or spacing tokens not already present in the Fanatics PDP Design System
- Interaction: Smooth Scroll to Customer Reviews
- Make the star rating row a tappable element
- On tap, trigger a smooth scroll animation that moves the viewport down to the Customer Reviews section at the bottom of the PDP screen
- Do not navigate to a new screen — the user stays on the same PDP, the page simply scrolls
- After scrolling, the Customer Reviews section header should be anchored at the top of the visible screen

# Prototype Flow
Show this as a 2-state interactive flow:
State 1: Full PDP with the inline star rating visible in its correct position
State 2: Same PDP scrolled down, with Customer Reviews section in view



# 4b.  Example Demo Feature: Add a ‘Size Finder’ 
Using the Fanatics PDP Design System, recreate the full Fanatics mobile PDP BuyBox and add a Size Finder feature with the following precise specifications:
- Trigger: 'Find My Size' Entry Point
- Place a 'Find My Size' text link directly below the size selector row within the BuyBox
- Style it as a subtle inline text link in Fanatics red, matching the secondary body text size already in the design system
- Do not add any background fill, border, or button container — it should feel native to the BuyBox, not bolted on
Component: Size Finder Bottom Sheet
- On tap, a bottom sheet modal slides up from the bottom of the screen, overlaying the PDP without navigating away
- The bottom sheet contains a single form with all 3 inputs visible at once:
Height — dropdown or stepper input (e.g. 5'10")
Weight — dropdown or stepper input (e.g. 180 lbs)
Fit Preference — 3-option toggle selector: Slim / Regular / Loose
- Include a 'Get My Size' primary CTA button at the bottom of the form, styled using the Fanatics primary button style from the design system
- Include a dismiss handle (pill bar) at the top of the bottom sheet, consistent with the design system's modal pattern
- Do not introduce new colors, fonts, spacing tokens, or component variants not already in the Fanatics PDP Design System
- Result State: Size Recommendation

After tapping 'Get My Size', transition the bottom sheet to a result state within the same modal — do not open a new screen
Display the recommended size prominently (e.g. 'We recommend a Large') with a one-line rationale (e.g. 'Based on your height, weight, and regular fit preference')

Include two actions:
'Select Large' — primary CTA button
'Back' — secondary text link to return to the input form

Interaction: Size Retained on Selector
- When the user taps 'Select Large', the bottom sheet dismisses with a slide-down animation
- The size 'L' in the BuyBox size selector becomes visually highlighted — filled background in Fanatics red, white text — indicating it is the active selected state
- This selected state must persist visibly on the PDP after the modal closes, confirming to the user their size has been retained

# Prototype Flow
Present as a 4-state interactive flow:
State 1: BuyBox with 'Find My Size' link visible, no size pre-selected
State 2: Bottom sheet open with all 3 input fields populated (demo data: 5'10", 180 lbs, Regular)
State 3: Bottom sheet result state showing 'We recommend a Large'
State 4: Bottom sheet dismissed, size 'L' highlighted in red on the size selector

# 4. Iterate with the prompt till you get the interactive flow right in the prototype 
