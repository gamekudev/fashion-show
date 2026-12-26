# Fashion Show — Modular 3D Characters (Blender)

Modular (*bongkar-pasang*) 3D character library built in Blender 5.3 using MPFB2, structured separately for **Wanita** (`01_Wanita`) and **Pria** (`02_Pria`).

## Files
- `barbie_mpfb.blend` — Main Blender scene
- `barbie_eyelash_alpha.png` — 2048×512 anti-aliased eyelash alpha texture (also packed inside `barbie_mpfb.blend`)

## Outliner Structure
- `00_Studio` — 3-point studio lighting & camera
- `01_Wanita`
  - `01_Wanita_Anatomy`
    - `W_01_Rig` (`Barbie_Body_MPFB.rig`)
    - `W_02_Body` (`Barbie_Body_MPFB` — seamless body mesh with anatomical vertex groups: `Part_Kepala`, `Part_Badan`, `Part_Tangan_L/R`, `Part_Kaki_L/R`)
    - `W_03_Mata` (`Barbie_Eye_L`, `Barbie_Eye_R`)
    - `W_04_BuluMata` (`Barbie_LashRibbon_L`, `Barbie_LashRibbon_R`)
    - `W_05_Alis` (`Barbie_Brow_L`, `Barbie_Brow_R`)
    - `W_06_Gigi` (`Barbie_Teeth`)
  - `01_Wanita_Hair` *(3 base hair types × 3 modular styles = 9 styles, 1-click folder toggle)*
    - `W_Hair_01_Ikal`
      - `W_Ikal_S1_LongWavy` — Long center-part waves
      - `W_Ikal_S2_SidePartBob` — Hollywood side-part shoulder waves
      - `W_Ikal_S3_HalfUpWaves` — Sleek half-up crown tie with back waves
    - `W_Hair_02_Keriting`
      - `W_Keriting_S1_LongBangs` — Voluminous spiral curls with curly bangs
      - `W_Keriting_S2_ShortAfroBob` — Chin-length bouncy curly afro bob
      - `W_Keriting_S3_HighPuff` — High gathered curly pineapple puff
    - `W_Hair_03_Lurus`
      - `W_Lurus_S1_LongSleek` — Long pin-straight center-part
      - `W_Lurus_S2_BobBangs` — Sleek chin-length bob with full bangs
      - `W_Lurus_S3_HighBunBangs` — Rounded high top bun with bangs
  - `01_Wanita_Outfits`
    - `W_Outfit_00_BaseUnderwear` (`Barbie_Underwear_Top`, `Barbie_Underwear_Bottom`)
- `02_Pria`
  - `02_Pria_Anatomy` (`P_01_Rig`, `P_02_Body`, `P_03_Mata`, `P_04_BuluMata`, `P_05_Alis`, `P_06_Gigi`)
  - `02_Pria_Hair`
  - `02_Pria_Outfits`
