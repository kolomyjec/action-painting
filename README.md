Explore Action Painting: Artist Algorithms

This document outlines the generative logic, palette configurations, and brush behaviors used to simulate the styles of the five distinct Abstract Expressionist artists featured in the Explore Action Painting application.

1. Jackson Pollock (The Drip)

Core Logic: Fluid Dynamics & Kinetic Simulation

Pollock's style is simulated not just by drawing lines, but by simulating the physical movement of an arm in motion.

Gestures:

drip: Uses a multi-jointed "arm" simulation (shoulder, elbow, wrist) with varying lengths and angular velocities. This creates the continuous, looping, self-avoiding lines characteristic of his work.

fling: A particle system that disperses dots (ellipses) outward from a center point, simulating the splatter of paint flung from a stick.

Palettes:

Classic: Muted earth tones, blacks, and silvers.

Blue Poles: Deep blues, oranges, and aluminum/silver.

Convergence: Bright primaries mixed with heavy black and white.

Code Behavior: * Uses quadratic curves (ctx.quadraticCurveTo) between history points to ensure smoothness.

Variable thickness based on velocity: the faster the "arm" moves, the thinner the line becomes.

2. Robert Motherwell (The Mass)

Core Logic: Architectural Weight & Bold Contrast

Motherwell's algorithm focuses on heavy, vertical presence and the tension between large black masses and the canvas.

Gestures:

tower: A vertical-dominant gesture with randomized horizontal jitter, creating pillar-like structures.

oval: A looping gesture constrained to small areas to create "bulbs" or "stones" often seen in his Elegy series.

Palettes:

Elegy: Dominant Black and White with Ochre/Brown accents.

Open: Cool Blues and Tans (referencing his Open series).

Lyric: High contrast Red and Black.

Code Behavior:

Significantly higher brush thickness (currentThickness ranges 50-120px).

Stroke opacity is high to create solid, flat forms rather than layered washes.

3. Helen Frankenthaler (The Soak)

Core Logic: Stain Painting & Fluid Accumulation

Frankenthaler's logic attempts to mimic the "soak-stain" technique where thinned paint soaks into unprimed canvas.

Gestures:

soak: A slow-moving "turtle" algorithm that moves in cardinal directions (Up, Down, Left, Right), occasionally turning.

Palettes:

Classic: Mountains and Sea colors (Teal, Pink, diluted Blue).

Canyon: Warm reds, oranges, and earthy washes.

Bay: Deep blues and greens.

Code Behavior:

Opacity Accumulation: The brush uses an extremely low opacity (alpha: 0.05). As the brush moves slowly over the same area, the color builds up, creating edges that are darker than the centers—a hallmark of liquid drying on fabric.

Large Radius: Uses the largest brush heads (60-150px) to simulate poured pools of paint.

4. Willem de Kooning (The Figure)

Core Logic: Hidden Structure & Aggressive Deconstruction

De Kooning's implementation is unique; it uses a hidden SVG source to trace loose "figurative" paths which are then distorted.

Gestures:

figurative: The brush follows pre-defined paths derived from a hidden SVG (containing shapes loosely based on Woman I), but adds massive "error" offsets and noise.

Palettes:

Classic: Fleshy pinks, yellows, and aggressive charcoal blacks.

Interchange: Yellows, creams, and greens.

Police Gazette: Bright greens, reds, and tans.

Code Behavior:

The "Dirty Brush": The brush is composed of 20 distinct "hairs." As it moves, these hairs separate and overlap, mixing colors (hsl variance) to simulate wet-on-wet oil painting.

Background Grids: The algorithm occasionally paints "zig-zag" tiles or "static cream" tiles in the background, referencing de Kooning's habit of scraping down or collaging elements.

5. Franz Kline (The Structure)

Core Logic: Tension & Negative Space Injection

Kline's black-and-white structures are often misunderstood as black paint on white canvas. In reality, he often painted the white over the black to carve out the forms.

Gestures:

structural: Uses angular velocity logic to create broad, sweeping girders and cross-beams.

Palettes:

Chief: Deep Blacks and dark Greys.

Mahoning: stark Black and White.

Accent: Black with rare flashes of deep Blue.

Code Behavior:

Negative Space Injection: This is the only artist algorithm with a logic flag isLightStroke. There is a ~35% chance the brush will switch to "White" or "Cream" with a massive width (40-80px).

Carving: These white strokes "cut" into the previously laid black strokes, refining the edges and creating the tense geometry Kline is famous for.

The "Mix" Algorithm

When the 🎲 Mix button is pressed, the simulation does not just pick one artist. It:

Randomizes Weights: It assigns a random percentage influence to each artist (normalized to 100%).

Randomizes Palettes: It independently swaps the palette for each artist (e.g., Pollock might use Blue Poles while Motherwell uses Lyric).

Gestalt Mode: If Kline's influence exceeds 70%, the simulation reduces the total number of brushes to 3, allowing for more negative space and dramatic composition.
