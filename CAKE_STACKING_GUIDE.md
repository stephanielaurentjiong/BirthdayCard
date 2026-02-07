# Cake Stacking Game Guide

## Overview
This is an interactive drag-and-drop cake stacking activity where users build a birthday cake by stacking layers in the correct sequence.

## Game Flow
1. User sees a white plate in the center and 4 cake pieces around the screen
2. User must drag each piece to the plate in the correct order:
   - **Step 1**: Purple base layer (bottom left)
   - **Step 2**: Cream/white layer (top right)
   - **Step 3**: Purple layer with sprinkles (bottom right)
   - **Step 4**: Blueberry topping (top left)
3. When a correct piece is dragged to the plate, it snaps into position
4. After all layers are stacked, a success message appears
5. User clicks "Continue" to go to the next activity

## File Location
- Main game: `/Birthday Card/cake-stacking.html`
- Assets referenced: Screenshots in `/Birthday Card/assets/`

## Features
- **Touch and Mouse Support**: Works on both desktop and mobile
- **Pixel Art Style**: SVG-based graphics matching the reference images
- **Sequence Validation**: Only accepts pieces in the correct order
- **Snap-to-Position**: Pieces automatically align when correctly placed
- **Responsive Design**: Adapts to different screen sizes

## Integration with Other Activities

### Previous Activity
Link from the envelope/letter activity:
```html
<button onclick="window.location.href='cake-stacking.html'">Open Card</button>
```

### Next Activity
Update line 253 in `cake-stacking.html`:
```javascript
function nextActivity() {
    window.location.href = 'balloon-pumping.html'; // Update with actual next page
}
```

## Customization Options

### Change Stacking Order
Edit the `stackOrder` array (line 170):
```javascript
const stackOrder = ['layer1', 'layer2', 'layer3', 'layer4'];
```

### Adjust Stack Positions
Modify `stackPositions` array (line 178-183):
```javascript
const stackPositions = [
    { x: window.innerWidth / 2, y: window.innerHeight / 2 + 20 },
    // ... adjust y values to change spacing
];
```

### Change Background Color
Update the gradient in CSS (line 17):
```css
background: linear-gradient(135deg, #2d9b8e 0%, #1a6b61 100%);
```

### Modify Instruction Text
Change line 149:
```html
<div class="instruction">Your custom message here!</div>
```

## Using Your Own Image Assets

If you want to use actual PNG images instead of SVG graphics:

1. Extract individual cake pieces from your screenshots
2. Save them as separate PNG files in the `/assets/` folder:
   - `purple-base.png`
   - `cream-layer.png`
   - `sprinkle-layer.png`
   - `blueberry.png`
   - `plate.png`

3. Replace the SVG content with image tags:
```html
<div class="cake-piece purple-base" id="layer1" data-order="1">
    <img src="assets/purple-base.png" alt="Purple base layer">
</div>
```

4. Update the plate background (line 34):
```css
.plate {
    background: url('assets/plate.png');
}
```

## Prompt to Generate/Modify This Game

### Full Generation Prompt
```
Create an interactive cake stacking game for a birthday card web application with the following requirements:

GAME MECHANICS:
- Drag-and-drop interface that works on both touch devices and mouse
- 4 cake pieces must be stacked in a specific order onto a central plate
- Stacking sequence: purple base layer → cream layer → purple sprinkle layer → blueberry topper
- Each piece only snaps into place when it's the correct piece in the sequence
- After completion, show a success message with a button to continue to the next activity

VISUAL DESIGN:
- Pixel art style with teal/turquoise gradient background
- White plate in the center of the screen
- Initial positions:
  * Purple base: bottom left
  * Cream layer: top right
  * Sprinkle layer: bottom right
  * Blueberry: top left
- When stacked correctly, layers should visually align on top of each other centered on the plate

TECHNICAL REQUIREMENTS:
- Pure HTML/CSS/JavaScript (no frameworks)
- Mobile-responsive design
- Smooth drag animations
- SVG-based graphics for cake pieces
- Clear instructions at the top of the screen
- Success modal with celebration message

CAKE LAYER DESCRIPTIONS:
1. Purple base: Wide purple/lavender rounded cake layer
2. Cream layer: Slightly smaller white/cream layer with pink decorative frosting
3. Sprinkle layer: Purple layer decorated with colorful sprinkles (pink, yellow, purple)
4. Blueberry: Small blue berry with green leaf on top

Please include proper touch event handling, validation for correct stacking order, and smooth visual feedback.
```

### Modification Prompts

**To add sound effects:**
```
Add sound effects to the cake stacking game:
- Gentle "whoosh" sound when dragging
- Satisfying "pop" or "click" when a piece snaps into place
- Celebration sound when the cake is complete
Use HTML5 Audio API with royalty-free sounds
```

**To add animations:**
```
Enhance the cake stacking game with animations:
- Pieces should slightly bounce when they snap into position
- Add a sparkle/confetti effect when each layer is placed correctly
- Make the completed cake gently wobble or have a subtle glow effect
Use CSS animations and/or JavaScript for smooth effects
```

**To add difficulty levels:**
```
Add a timer challenge mode to the cake stacking game:
- Include a countdown timer (e.g., 30 seconds)
- Show time taken to complete
- Display encouraging messages based on completion time
- Option to retry for better time
```

**To make it educational:**
```
Add educational elements to the cake stacking game:
- Display the name of each layer when hovering/touching
- Include fun facts about cake baking after completion
- Add measurement indicators (show each layer's "height")
- Include a recipe card that unlocks after stacking
```

## Testing Checklist

- [ ] Pieces can be dragged on desktop (mouse)
- [ ] Pieces can be dragged on mobile (touch)
- [ ] Only correct pieces snap to plate in order
- [ ] Wrong pieces return to original position or can be freely moved
- [ ] Success message appears after all 4 pieces are stacked
- [ ] "Continue" button navigates to next activity
- [ ] Works on different screen sizes (responsive)
- [ ] Works in Chrome, Safari, Firefox
- [ ] No console errors
- [ ] Visual alignment looks correct on both desktop and mobile

## Future Enhancements

1. **Add a hint system**: Show which piece should be placed next
2. **Undo functionality**: Allow users to remove incorrectly placed pieces
3. **Progress indicator**: Show "Layer 1 of 4" etc.
4. **Accessibility**: Add keyboard navigation and screen reader support
5. **Animations**: Add celebratory particles/confetti when complete
6. **Sound effects**: Add gentle sounds for drag and successful placement
7. **Save progress**: Remember if user completed this activity
8. **Difficulty modes**: Easy (any order) vs. Hard (specific order)

## Notes

- The game uses pixel-art SVG graphics that match the style of your reference images
- All code is contained in a single HTML file for easy deployment
- The game is part of a larger birthday card sequence
- Currently uses placeholder alert for next activity - update with actual navigation
