# Motion

Name the change a person needs to understand. A pressed control confirms input, an expanding row preserves context and a moving marker connects two values. If movement only delays a repeated action, remove it.

| Event | Starting treatment | Interruption |
| --- | --- | --- |
| Press | Immediate contrast change, 120ms release | Reset on pointer cancellation |
| Popover | 160ms fade from the trigger edge | Reverse from current position |
| Navigation | 220ms shared-axis movement when hierarchy matters | Most recent destination wins |
| Chart entry | Reveal the actual path once in reading order | Show final values on interaction |
| Chart update | Interpolate matching data keys over 300ms | Start from displayed values |

Use a crossfade when axes, units or categories change incompatibly. Never imply that missing observations are zero. Keep labels readable and values available during transitions. Coordinate related elements with a shared start. Stagger only when order conveys information.

## Direct manipulation

Follow the pointer during contact. On release choose a destination from position and velocity. Allow a second grab during settling. Handle lost capture, cancellation and nested scroll. Offer a button or keyboard equivalent. For native sheets prefer platform behavior. In Expo keep continuous gesture updates on the UI thread when supported and commit the resulting state once.

## Diagnose

Observe a representative interaction. Separate latency before movement, uneven frames during movement and snapping on completion. Check expensive layout reads, painting, compositing and competing work. Prefer transforms and opacity for movement. Avoid permanent layer promotion. Stop background loops offscreen.

Gate hover feedback by actual pointer capability. With reduced motion, remove parallax, travel and decorative loops. Keep immediate selection and completion cues. For motion reviews report trigger, observed symptom, likely cause and smallest useful change. For discovery-only work rank opportunities without modifying source.
