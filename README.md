# Fashion Show — AAA Modular 3D Characters (Blender + Godot Ready)

AAA-upgraded modular (*bongkar-pasang*) 3D character library built in Blender 5.3 using **MPFB2** + MakeHuman Community CC0/CC-BY low-poly hair-cards, optimized for **Godot (Web & Mobile)** export.

## Modular Files
- `wanita_base.blend` — Lightweight AAA base character (`00_Studio`, `01_Wanita_Anatomy`, `W_Outfit_00_BaseUnderwear`)
- `wanita_hair.blend` — Lightweight low-poly MPFB2 hair-cards library (`01_Wanita_Hair`: 3 hair types × 3 styles = 9 hairstyles, textures packed)
- `wanita_outfits.blend` — Pure outfit library (`01_Wanita_Outfits`: Tops, Bottoms, Dresses, Footwear, Accessories)
- `stage_fashion_show.blend` — Ultra-lightweight modular Fashion Show runway stage (`03_Stage_FashionShow`, 1,204 polys)
- `barbie_mpfb.blend` — Full master scene combining AAA Base + 9 MPFB2 Hairstyles + 23 Outfits + 4 Animations + Runway Stage
- `barbie_eyelash_alpha.png` — 2048×512 anti-aliased eyelash alpha texture (also packed inside `.blend`)

## Outliner Structure (`01_Wanita`)
- `00_Studio` — AgX 4-point fashion studio lighting & camera
- `01_Wanita_Anatomy`
  - `W_01_Rig` (`Barbie_Body_MPFB.rig`) — includes **4 seamless looping NLA-stashed animations (30fps, Godot `.glb` ready)**:
    - `Idle_DressingRoom` (96f — relaxed model stance + gentle breathing, default active)
    - `Walk_Catwalk` (40f — narrow centerline runway walk + hip sway)
    - `Pose_Runway_01` (60f — confident end-of-runway hip pose)
    - `Pose_Runway_02_Turn` (60f — 3/4 over-the-shoulder glam pose)
  - `W_02_Body` (`Barbie_Body_MPFB` — AAA PBR skin with micro-pores & SSS, anatomical vertex groups `Part_Kepala`, `Part_Badan`, `Part_Tangan_L/R`, `Part_Kaki_L/R`, plus **16 Godot-ready BlendShapes**):
    - **4 Eye Shapes**: `EyeShape_CatEye`, `EyeShape_DoeBig`, `EyeShape_Almond`, `EyeShape_Sultry`
    - **8 Facial/Eye Expressions**: `Expr_Blink`, `Expr_Wink_L`, `Expr_Wink_R`, `Expr_Smile_Soft`, `Expr_Smile_Big`, `Expr_Fierce_Runway`, `Expr_Surprised`, `Expr_Pout_Kiss`
    - **4 Lip Shapes**: `LipShape_Plump`, `LipShape_Thin`, `LipShape_Heart`, `LipShape_Wide`
  - `W_03_Mata` *(9 modular 1-click Outliner eye colors sharing 1 low-poly MPFB2 mesh, 86 polys)*: `W_Eye_01_Blue` *(default)*, `W_Eye_02_Bluegreen`, `W_Eye_03_Brown`, `W_Eye_04_Hazel`, `W_Eye_05_Deepblue`, `W_Eye_06_Green`, `W_Eye_07_Grey`, `W_Eye_08_Ice`, `W_Eye_09_Lightblue`
  - `W_04_BuluMata` *(4 official MPFB2 upper+lower eyelash styles, 1-click Outliner, auto-synced via Drivers)*: `W_Lash_01_Natural`, `W_Lash_02_Classic`, `W_Lash_03_Glam` *(default)*, `W_Lash_04_Dramatic`
  - `W_05_Alis` *(6 curated official MPFB2 eyebrow styles, 1-click Outliner, auto-synced via Drivers)*: `W_Brow_01_Natural`, `W_Brow_02_SoftArch` *(default)*, `W_Brow_03_Defined`, `W_Brow_04_SlimArch`, `W_Brow_05_FullRunway`, `W_Brow_06_HighGlam`
  - `W_06_Gigi` (`Barbie_Teeth_MPFB` + `Barbie_Tongue_MPFB` — official sculpted MPFB2 teeth, gums & tongue)
- `01_Wanita_Hair` *(3 types × 3 modular MPFB2 hair-card styles = 9 styles, 1-click Eye-icon toggle)*
  - `W_Hair_01_Ikal`: `W_Ikal_S1_LongWaves`, `W_Ikal_S2_WavyBob`, `W_Ikal_S3_PrincessWaves`
  - `W_Hair_02_Keriting`: `W_Keriting_S1_LongCurly`, `W_Keriting_S2_CurlyBob`, `W_Keriting_S3_CurlyVol`
  - `W_Hair_03_Lurus`: `W_Lurus_S1_LongSleek`, `W_Lurus_S2_BobBangs`, `W_Lurus_S3_HighBun`
- `01_Wanita_Outfits` *(22 modular mix-and-match items across 5 slots, rigged to `Barbie_Body_MPFB.rig`, 1-click Eye-icon toggle)*
  - `W_Outfit_00_BaseUnderwear` *(hidden by default when wearing outfits, 1-click toggle)*
  - `W_Outfit_01_Tops` (4): `W_Top_01_ChicBlouse`, `W_Top_02_BodiceTop`, `W_Top_03_TurtleneckHalter`, `W_Top_04_KeyholeTank`
  - `W_Outfit_02_Bottoms` (5): `W_Bottom_01_PleatedSkirt`, `W_Bottom_02_MiniSkirt`, `W_Bottom_03_TieredMiniSkirt`, `W_Bottom_04_WoolPants`, `W_Bottom_05_JeansShorts`
  - `W_Outfit_03_Dresses` (4): `W_Dress_01_CocktailDress`, `W_Dress_02_CutOutDress`, `W_Dress_03_HalterMidi`, `W_Dress_04_StraplessRuffle`
  - `W_Outfit_04_Footwear` (4): `W_Shoes_01_RunwayPumps`, `W_Shoes_02_KneeBoots`, `W_Shoes_03_AnkleBoots`, `W_Shoes_04_BalletFlats`
  - `W_Outfit_05_Accessories` (6): `W_Acc_01_Necklace`, `W_Acc_02_ClutchBag`, `W_Acc_03_LeopardGlasses`, `W_Acc_04_FashionShades`, `W_Acc_05_FedoraHat`, `W_Acc_06_GoldEarrings`
- `02_Pria` — Matching placeholder hierarchy ready for Male character
- `03_Stage_FashionShow` *(1,204 polys total, Godot Web/Mobile ready, 1-click Eye-icon toggle)*
  - `S_01_RunwayDeck` — Glossy obsidian catwalk (`Z=0.0`), gold trim, warm/rose LED edge strips, photographer pit barrier
  - `S_02_BackdropArch` — Gold-framed backstage portal arch, glowing LED video screen, 4 architectural light pillars
  - `S_03_SeatingVIP` — 2-tier velvet VIP runway benches flanking both sides
  - `S_04_TrussLighting` — Overhead matte-black stage truss, spotlight cans, and runway spotlights
