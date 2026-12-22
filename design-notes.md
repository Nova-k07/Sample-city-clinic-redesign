# Sample City Clinic — design notes

## Five priority UI problems
1. **Fixed 1,150px width/floats:** patients on phones must pan sideways and may miss content.
2. **Clashing colours/weak contrast:** the page feels chaotic and is harder to read.
3. **Tiny, vague actions:** “click here”, “book” and “ok” do not explain outcomes.
4. **Unstructured doctor details:** fees, hours and availability are difficult to compare.
5. **Unlabelled form/no feedback:** patients cannot tell what is required or whether a request worked.

## Theme
- **Light:** primary `#1D5C57`; secondary `#E6F1EE`; background `#F5F8F7`; text `#172B29`; success `#176B4D`; warning `#805300`; error `#B42318`.
- **Dark:** primary `#A7DED3`; secondary `#243C39`; background `#101B1A`; text `#F2F7F6`; success `#91D6B3`; warning `#F4CE79`; error `#FFAAA2`.
- **Type:** Manrope 700–800 headings; DM Sans 400–700 body. Body 16px/1.6, helper 13–14px, section headings 29–39px, hero 38–62px.
- **Rules:** 4–80px spacing scale; 10px controls, 16px cards, 24px feature panels; soft card, medium form, large hero shadows. Buttons: bold, pill-shaped, 44px minimum, visible focus; one filled primary and outlined secondary.
- **Rejected palette:** cobalt and bright orange felt like a finance dashboard and competed with emergency red. Teal is calmer for a care setting.

## Design questions
- **First action:** “Book an appointment” is the primary filled teal action in the header and hero; “Meet our doctors” is secondary.
- **Red:** reserved for emergency information and form errors, so it signals urgency without making routine care feel alarming.
- **Children’s hospital:** keep hierarchy, readability, contrast, spacing, form behaviour and theme structure; use warmer accents, friendlier illustration and family-focused language.

## Decisions and alternatives
1. **Comparable doctor cards** expose fees, experience, schedules and availability. I rejected stock portraits because these doctors are fictional and no licensed photos were supplied.
2. **One structured form with inline validation** is quicker than a multi-step wizard for this short task, especially on phones.

## More time / AI use
I would connect a real booking service, verify contact details and schedules, test with older adults/caregivers, and conduct a full assistive-technology review. I used ChatGPT to review the starter, identify UI issues, draft the implementation and edit these notes. I changed the generic suggestion to use stock-doctor photos: I used an original CSS illustration and initials instead. The supplied emergency number is sample data and must be verified before launch.

## Contrast spot-check
Selected text pairs exceed 4.5:1: light body/background 13.90:1, light muted/background 5.71:1, light button 7.72:1; dark body/background 16.26:1, dark muted/background 9.55:1, dark button 10.16:1. Recheck after content or token changes.
