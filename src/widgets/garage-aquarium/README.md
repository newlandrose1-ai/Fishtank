# Garage Aquarium Widget

Self-contained React + Tailwind + Canvas2D mini-game widget featuring a flush square stack of multi-sized, black-rimmed glass fish tanks in a cel-shaded garage scene.

## Included Files

- `index.ts` — Public exports (`GarageAquariumWidget`, `TankCanvas`, types, presets)
- `GarageAquariumWidget.tsx` — Flush 12x12 square tank stack on a garage tarp with tap-to-zoom inspection
- `TankCanvas.tsx` — Individual black-rimmed aquarium tank and pointer water interaction
- `TankExpandedModal.tsx` — Zoomed-in tank view with 3-tier upgrades and water/lighting controls
- `waterRenderer.ts` — Cel-shaded anime spring-wave surface physics, stepped water bands, floor caustics, bubbles, and 3-tier decor (plants, caves, driftwood, floating pads)
- `presets.ts` — 8 default stacked tanks (`18G`, `45G`, `15G`, `55G`, `32G`, `40G`, `8G`, `65G`) forming a flush 12x12 square
- `types.ts` — TypeScript contracts for tanks, future fish entities, and callbacks
- `audio.ts` — Zero-dependency Web Audio API splash & bubble feedback

## Quick Drop-In Usage

```tsx
import { GarageAquariumWidget } from './widgets/garage-aquarium';

export function MyGameScreen() {
  return (
    <GarageAquariumWidget
      garageBackdropUrl="/assets/aistudio/Garage_Hero_da7a334f.jpg"
      soundEnabled={true}
      onSelectTank={(tank) => {
        console.log('Selected tank:', tank?.id);
      }}
      onWaterTap={({ tankId, normX, normY }) => {
        console.log('Water disturbed:', tankId, normX, normY);
      }}
    />
  );
}
```

## Connecting Unlockable Fish Later

Pass an array of `fish` entities and an optional `renderFishLayer` Canvas2D callback when your host project unlocks species:

```tsx
<GarageAquariumWidget
  fish={unlockedFish}
  renderFishLayer={(ctx, tank, fishInTank, bounds) => {
    // Draw swimming fish between waterTopY and floorY
  }}
/>
```

## Requirements in Host Project

- React 18+ or 19+
- Tailwind CSS v4 (or v3 with standard utility classes)
