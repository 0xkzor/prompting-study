# 3D by code

Light, material and camera. 36 words.

## Start with these

### Global illumination

Instead of: make it look more real
Meaning: Light that bounces from one thing onto another.
Use it when: The light looks flat and the shadows are pure black.
What you get: Shadows fill with soft colour from nearby things. This is the biggest step from fake to real.
Say: Make a 3D room with a red wall. Render the room with global illumination, so light bounces off the red wall onto the floor.

### HDRI

Instead of: better lighting
Meaning: A full 360 degree photo of a place, used as the light.
Use it when: Shiny things have nothing to reflect.
What you get: Real reflections and natural light from one single file.
Say: Make a 3D perfume bottle. Light the scene with a soft studio HDRI and turn off the other lights.

### PBR materials

Instead of: make it look like real metal
Meaning: Surfaces that follow the rules of real light: colour, metal, roughness.
Use it when: Everything looks like the same plastic.
What you get: Metal looks like metal and plastic looks like plastic, in any light.
Say: Make a 3D ring on a small base. Use PBR materials: brushed gold for the ring, rough stone for the base.

### Subsurface scattering

Instead of: the skin looks like plastic
Meaning: Light going a little way into a thing and coming out softly.
Use it when: Skin, wax or leaves look hard.
What you get: Skin, wax, milk and leaves look soft and alive.
Say: Make a 3D hand. Add subsurface scattering to the skin with a warm red tint, light from behind.

### Ambient occlusion

Instead of: things look like they’re floating
Meaning: Soft darkness in corners and where things touch.
Use it when: Things don’t look like they touch the floor.
What you get: Objects sit firmly on the ground and small details show.
Say: Turn on ambient occlusion so every contact point gets a soft dark edge.

### Rim light

Instead of: it disappears in the background
Meaning: A light from behind that draws a bright edge.
Use it when: A dark thing disappears on a dark background.
What you get: The object stands out from a dark background, like in a film.
Say: Make a 3D black bottle. Add a cool rim light from behind left, on a near-black background.

### Depth of field

Instead of: blur the back
Meaning: Only one distance is sharp. Everything else goes soft.
Use it when: You want people to look at one thing.
What you get: The eye goes to one thing, and it looks like a real camera.
Say: Make three 3D cups in a row. Use shallow depth of field. Focus on the front cup, f/1.8.

### Bevel

Instead of: the edges look fake
Meaning: A tiny rounded cut on every sharp edge.
Use it when: Corners look too sharp to be real.
What you get: Edges catch the light, like every real object. A small change that helps a lot.
Say: Add a small bevel to all hard edges, about 2% of the size.

### Displacement

Instead of: make it bumpy for real
Meaning: Pushing the surface in and out using a pattern.
Use it when: A picture of bumps is not enough, you need real ones.
What you get: Real bumps that change the outline and cast shadows, not a flat picture of bumps.
Say: Make a 3D rock. Use displacement on the rock with a noise texture, medium height.

### Volumetric light

Instead of: light rays in the air
Meaning: Light you can see, because it passes through dust or fog.
Use it when: The room has light but no mood.
What you get: Strong mood: beams through a window, or a stage.
Say: Make a 3D room with one window. Add volumetric light coming through the window, with very thin fog.

## Light and shadow

### Three-point lighting

Instead of: light it properly
Meaning: A main light, a soft fill and a back light.
Use it when: You show one product or person.
What you get: A clean studio look.
Say: Make a 3D perfume bottle on a table. Use three-point lighting: key on the left, soft fill on the right, light from behind.

### Key light

Instead of: the main light
Meaning: The strongest light in the scene.
Use it when: Light comes from everywhere and shows nothing.
What you get: Clear direction and shape.
Say: Make a 3D perfume bottle on a table. Put one key light high on the left at 45 degrees.

### Fill light

Instead of: the shadows are too dark
Meaning: A weak light that softens shadows.
Use it when: One side is lost in black.
What you get: You can see into the dark side.
Say: Add a fill light at a quarter of the key light’s strength.

### Area light

Instead of: softer light
Meaning: A light with size, like a window.
Use it when: Shadows have hard, sharp edges.
What you get: Soft shadow edges.
Say: Make a 3D perfume bottle on a table. Use one large area light above, 2 metres wide.

### Soft shadows

Instead of: the shadow looks cut out
Meaning: Shadows that get blurrier further away.
Use it when: The shadow looks like a sticker.
What you get: It looks like a photo.
Say: Use soft shadows, sharp near the object and blurry far away.

### Contact shadow

Instead of: it isn’t touching the table
Meaning: A thin dark shadow right where things meet.
Use it when: Objects seem to hover.
What you get: Things sit on the floor.
Say: Add a contact shadow under every object.

### Caustics

Instead of: light through glass on the table
Meaning: Bright patterns made by glass or water.
Use it when: Glass has a plain grey shadow.
What you get: Glass feels real.
Say: Turn on caustics so the bottle throws bright lines on the table.

### Emissive material

Instead of: make this part light up
Meaning: A surface that gives out light.
Use it when: A lamp looks painted, not lit.
What you get: Screens, neon and lava.
Say: Make a 3D perfume bottle on a table. Make the sign an emissive material, warm orange, lighting the wall.

### Colour temperature

Instead of: warmer light
Meaning: How orange or blue the light is.
Use it when: The mood of the light is wrong.
What you get: Morning, noon or night in one number.
Say: Make a 3D perfume bottle on a table. Set the lamp’s colour temperature to 2700K and the window’s to 6500K.

### Exposure

Instead of: too dark or too bright
Meaning: How much light the camera takes in.
Use it when: White parts are just white.
What you get: Nothing is burnt out or lost.
Say: Lower the exposure by half a stop. The white wall must keep its detail.

### Tone mapping

Instead of: the bright parts look burnt
Meaning: Fits very bright light into a normal screen.
Use it when: Highlights look harsh and digital.
What you get: Soft highlights, like film.
Say: Make a 3D perfume bottle on a table. Use filmic tone mapping (AgX or ACES).

### God rays

Instead of: light through the trees
Meaning: Visible beams of light in dusty air.
Use it when: A forest or a church looks flat.
What you get: A big, dramatic moment.
Say: Add god rays through the trees, thin mist, sun low behind.

### Low-key lighting

Instead of: dark and moody
Meaning: Mostly dark, with a little light.
Use it when: You want it to look expensive.
What you get: Mystery and luxury.
Say: Make a 3D perfume bottle on a table. Use low-key lighting: black background, one narrow light on the edge.

## Surface and shape

### Roughness

Instead of: make it less shiny
Meaning: How blurry the reflections are.
Use it when: Everything shines the same way.
What you get: Matte, satin or mirror.
Say: Make a 3D perfume bottle on a table. Set the cap’s roughness to 0.35 and the glass to 0.02.

### Metallic

Instead of: look like metal
Meaning: Tells the surface it’s metal.
Use it when: Metal looks like grey paint.
What you get: Coloured, strong reflections.
Say: Make a 3D perfume bottle on a table. Make the cap metallic 1, brushed gold.

### Normal map

Instead of: small details without weight
Meaning: A picture that fakes tiny bumps.
Use it when: Close up, the surface is empty.
What you get: Detail with no extra shape.
Say: Make a 3D perfume bottle on a table. Add a normal map of leather grain to the box.

### Fresnel

Instead of: shiny at the edges
Meaning: More reflection when you look from the side.
Use it when: Glass looks flat in the middle and at the edge.
What you get: Real glass, water and paint.
Say: Make a 3D perfume bottle on a table. Use Fresnel reflections on the glass, stronger at the edges.

### Clearcoat

Instead of: like a car’s paint
Meaning: A thin glossy layer on top.
Use it when: Paint looks dry.
What you get: Deep, rich colour.
Say: Make a 3D sports car. Add a clearcoat over the red paint, very smooth.

### Transmission

Instead of: make it see-through
Meaning: Light passing through a material.
Use it when: Glass looks like faded plastic.
What you get: Glass, water and jelly.
Say: Make a 3D perfume bottle on a table. Set transmission to 1 and IOR to 1.5 for the glass.

### Anisotropic

Instead of: brushed metal lines
Meaning: Reflections stretched in one direction.
Use it when: Metal looks too perfect.
What you get: Pans, watches and hair.
Say: Make a 3D steel pan. Make the lid anisotropic, like brushed steel, with circular lines.

### UV unwrap

Instead of: the picture is stretched on it
Meaning: Lays the surface flat so a picture fits.
Use it when: A label or pattern looks pulled.
What you get: No stretched textures.
Say: UV unwrap the bottle so the label isn’t stretched.

### Low poly

Instead of: simple and blocky
Meaning: Few flat faces.
Use it when: You want a simple game look.
What you get: A light, toy-like style.
Say: Make it low poly, under 800 faces, with flat colours.

### Subdivision surface

Instead of: make it rounder
Meaning: Splits faces to make the shape smooth.
Use it when: You can see flat faces on a round thing.
What you get: Smooth, soft forms.
Say: Add a subdivision surface, level 3, with firm edges at the neck.

### Procedural texture

Instead of: natural pattern without a photo
Meaning: A pattern made by maths.
Use it when: A photo texture repeats like tiles.
What you get: It never repeats.
Say: Make a 3D marble table. Use a procedural texture for the marble, veins at two sizes.

### Imperfections

Instead of: it looks too perfect
Meaning: Dust, scratches and fingerprints.
Use it when: It’s clean like a computer made it.
What you get: It feels used and real.
Say: Add small imperfections: light fingerprints on the glass and dust in the corners.

### Turntable

Instead of: show it from all sides
Meaning: The object turns once around.
Use it when: You sell or show a product.
What you get: People see the whole thing.
Say: Render a turntable: one full turn in 6 seconds, camera still.
