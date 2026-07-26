The best way to share frontend requirements depends on what you're trying to communicate. Since UI design involves both visual layout and data state management, here is the format that gives me the clearest, most precise understanding:

1. For Visual Layout & Component Structure
Images / Screenshots / Wireframes: Uploading a photo, screenshot, hand-drawn sketch, or Figma export is by far the fastest way to communicate layout. When you upload an image, I can directly analyze component placement, colors, charts, and metric cards.

Annotated Text (Alternative): If you don't have an image, a simple ASCII layout or structured text list works great (e.g., "Top header has site selector, main grid has 4 metric cards, bottom section has live telemetry chart").

2. For UI State & Behavior (Like the "Persist Data After Refresh/Logout" Requirement)
For data behavior, a quick User Story + Data Flow bullet list is best:

Trigger: What does the user do? (e.g., Refresh page, log back in).

Expected State: What should be visible? (e.g., Last known SOC, Voltage, and Active Power metrics for BESS-CONTAINER-01).

Source: Where should it load from? (e.g., LocalStorage vs. Go API /api/v1/telemetry/history).
