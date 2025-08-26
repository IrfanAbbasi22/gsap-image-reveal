# 🎨 Animation Details

## Image Reveal Sequence
Each image goes through a three-stage animation:

1. **Reveal from Top**: `clip-path: inset(100% 0px 0%)` → `inset(0% 0px 0%)`
2. **Scale Animation**: `scale(1.2)` → `scale(1)`
3. **Hide to Bottom**: `clip-path: inset(0% 0px 0%)` → `inset(0% 0px 100%)`

## Scroll Trigger Configuration
- **Trigger**: Each image's track element
- **Start**: When track enters viewport (`top bottom`)
- **End**: When track leaves viewport (`bottom top`)
- **Scrub**: Animations are tied to scroll position
- **Toggle Actions**: `play reverse play reverse` for bidirectional animation


## Usage
- **Scroll down** to see images reveal with smooth animations
- **Scroll up** to see animations reverse
- **Responsive**: Works on both desktop and mobile devices