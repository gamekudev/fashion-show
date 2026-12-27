# Fashion Show — AAA Modular 3D Characters (Blender + Godot Ready)

AAA-upgraded modular (*bongkar-pasang*) 3D character library built in Blender 5.3 using **MPFB2** + MakeHuman Community CC0/CC-BY low-poly hair-cards, optimized for **Godot (Web & Mobile)** export.

## Modular Files
- `wanita_base.blend` — Lightweight AAA base character (`00_Studio`, `01_Wanita_Anatomy`, `W_Outfit_00_BaseUnderwear`)
- `wanita_hair.blend` — Lightweight low-poly MPFB2 hair-cards library (`01_Wanita_Hair`: 3 hair types × 3 styles = 9 hairstyles, textures packed)
- `wanita_outfits.blend` — Pure outfit library (`01_Wanita_Outfits`: Tops, Bottoms, Dresses, Footwear, Accessories)
- `barbie_mpfb.blend` — Full master scene combining AAA Base + 9 MPFB2 Hairstyles + Batch 1 Outfits
- `barbie_eyelash_alpha.png` — 2048×512 anti-aliased eyelash alpha texture (also packed inside `.blend`)

## Outliner Structure (`01_Wanita`)
- `00_Studio` — AgX 4-point fashion studio lighting & camera
- `01_Wanita_Anatomy`
  - `W_01_Rig` (`Barbie_Body_MPFB.rig`)
  - `W_02_Body` (`Barbie_Body_MPFB` — AAA PBR skin with micro-pores & SSS, anatomical vertex groups `Part_Kepala`, `Part_Badan`, `Part_Tangan_L/R`, `Part_Kaki_L/R`, plus **12 Godot-ready BlendShapes**):
    - **4 Eye Shapes**: `EyeShape_CatEye`, `EyeShape_DoeBig`, `EyeShape_Almond`, `EyeShape_Sultry`
    - **8 Facial/Eye Expressions**: `Expr_Blink`, `Expr_Wink_L`, `Expr_Wink_R`, `Expr_Smile_Soft`, `Expr_Smile_Big`, `Expr_Fierce_Runway`, `Expr_Surprised`, `Expr_Pout_Kiss`
  - `W_03_Mata` (`Barbie_Eyes_MPFB` — official low-poly MPFB2 eyes with **9 packed realistic iris material presets**: `Mat_Eye_Blue`, `Mat_Eye_Bluegreen`, `Mat_Eye_Brown`, `Mat_Eye_Brownlight`, `Mat_Eye_Deepblue`, `Mat_Eye_Green`, `Mat_Eye_Grey`, `Mat_Eye_Ice`, `Mat_Eye_Lightblue`)
  - `W_04_BuluMata` (`Barbie_LashRibbon_L/R`) & `W_05_Alis` (`Barbie_Brow_L/R`) — rigged + auto-synced with all 12 facial BlendShapes via Drivers (Godot `.glb` compatible)
  - `W_06_Gigi` (`Barbie_Teeth_MPFB` — official sculpted MPFB2 teeth & gums)
- `01_Wanita_Hair` *(3 types × 3 modular MPFB2 hair-card styles = 9 styles, 1-click Eye-icon toggle)*
  - `W_Hair_01_Ikal`: `W_Ikal_S1_LongWaves`, `W_Ikal_S2_WavyBob`, `W_Ikal_S3_PrincessWaves`
  - `W_Hair_02_Keriting`: `W_Keriting_S1_LongCurly`, `W_Keriting_S2_CurlyBob`, `W_Keriting_S3_CurlyVol`
  - `W_Hair_03_Lurus`: `W_Lurus_S1_LongSleek`, `W_Lurus_S2_BobBangs`, `W_Lurus_S3_HighBun`
- `01_Wanita_Outfits` *(5 mix-and-match modular slots, woven PBR fabrics, rigged to `Barbie_Body_MPFB.rig`)*
  - `W_Outfit_00_BaseUnderwear`
  - `W_Outfit_01_Tops` → `W_Top_01_ChicBlouse`
  - `W_Outfit_02_Bottoms` → `W_Bottom_01_PleatedSkirt`
  - `W_Outfit_03_Dresses` → `W_Dress_01_CocktailDress`
  - `W_Outfit_04_Footwear` → `W_Shoes_01_RunwayPumps`
  - `W_Outfit_05_Accessories` → `W_Acc_01_Necklace`, `W_Acc_02_ClutchBag`
- `02_Pria` — Matching placeholder hierarchy ready for Male character
