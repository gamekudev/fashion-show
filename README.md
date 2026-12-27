# Fashion Show — Modular 3D Characters (Blender)

Modular (*bongkar-pasang*) 3D character library built in Blender 5.3 using MPFB2, structured separately for **Wanita** (`01_Wanita`) and **Pria** (`02_Pria`).

## Modular Files
- `wanita_base.blend` — Lightweight base character (`00_Studio`, `01_Wanita_Anatomy`, `W_Outfit_00_BaseUnderwear`)
- `wanita_hair.blend` — Pure hair library (`01_Wanita_Hair`: 3 hair types × 3 styles = 9 modular hairstyles)
- `wanita_outfits.blend` — Pure outfit library (`01_Wanita_Outfits`: Tops, Bottoms, Dresses, Footwear, Accessories)
- `barbie_mpfb.blend` — Full master scene combining Base + Hair + Outfits
- `barbie_eyelash_alpha.png` — 2048×512 anti-aliased eyelash alpha texture (also packed inside `.blend`)

## Outliner Structure (`01_Wanita`)
- `00_Studio` — 3-point studio lighting & camera
- `01_Wanita_Anatomy`
  - `W_01_Rig` (`Barbie_Body_MPFB.rig`)
  - `W_02_Body` (`Barbie_Body_MPFB` + anatomical vertex groups: `Part_Kepala`, `Part_Badan`, `Part_Tangan_L/R`, `Part_Kaki_L/R`)
  - `W_03_Mata`, `W_04_BuluMata`, `W_05_Alis`, `W_06_Gigi`
- `01_Wanita_Hair` *(3 types × 3 modular styles = 9 styles, 1-click folder toggle)*
  - `W_Hair_01_Ikal`: `W_Ikal_S1_LongWavy`, `W_Ikal_S2_SidePartBob`, `W_Ikal_S3_HalfUpWaves`
  - `W_Hair_02_Keriting`: `W_Keriting_S1_LongBangs`, `W_Keriting_S2_ShortAfroBob`, `W_Keriting_S3_HighPuff`
  - `W_Hair_03_Lurus`: `W_Lurus_S1_LongSleek`, `W_Lurus_S2_BobBangs`, `W_Lurus_S3_HighBunBangs`
- `01_Wanita_Outfits` *(5 mix-and-match modular slots, rigged to `Barbie_Body_MPFB.rig`)*
  - `W_Outfit_00_BaseUnderwear`
  - `W_Outfit_01_Tops` → `W_Top_01_ChicBlouse`
  - `W_Outfit_02_Bottoms` → `W_Bottom_01_PleatedSkirt`
  - `W_Outfit_03_Dresses` → `W_Dress_01_CocktailDress`
  - `W_Outfit_04_Footwear` → `W_Shoes_01_RunwayPumps`
  - `W_Outfit_05_Accessories` → `W_Acc_01_Necklace`, `W_Acc_02_ClutchBag`
- `02_Pria` — Matching placeholder hierarchy ready for Male character
