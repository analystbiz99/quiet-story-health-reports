# Test list

Version 2026-12-04.3. Made from the server's list; don't edit by hand (run `tools/make_tests_md.py`).

Use the **key** in `results[].test`. A test that isn't here uses `other` with its printed name.
**Chart unit** is the unit the page converts to; copy the unit as printed and the server converts it. "(as printed)": the page keeps the lab's unit.

## Liver

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `alt` | SGPT (ALT) | SGPT, ALT, Alanine Aminotransferase, Alanine Transaminase, SGPT/ALT, ALT (SGPT) | U/L |
| `ast` | SGOT (AST) | SGOT, AST, Aspartate Aminotransferase, Aspartate Transaminase, SGOT/AST, AST (SGOT) | U/L |
| `ast_alt_ratio` | SGOT/SGPT ratio | SGOT/SGPT Ratio, SGOT:SGPT Ratio, SGOT/SGPT, AST/ALT Ratio, AST:ALT Ratio, AST/ALT, De Ritis Ratio | (none) |
| `ggt` | GGT | GGT, Gamma GT, Gamma Glutamyl Transferase, Gamma-Glutamyl Transpeptidase, GGTP | U/L |
| `alp` | Alkaline Phosphatase (ALP) | ALP, Alkaline Phosphatase, Alk Phos, SAP, Alkaline Phosphatase, Serum | U/L |
| `bilirubin_total` | Bilirubin, total | Total Bilirubin, Bilirubin Total, S. Bilirubin, Serum Bilirubin (Total), Bilirubin Total, Serum | mg/dL |
| `bilirubin_direct` | Bilirubin, direct | Direct Bilirubin, Bilirubin Direct, Conjugated Bilirubin, Bilirubin Direct, Serum, BILIRUBIN CONJUGATED (DIRECT) | mg/dL |
| `bilirubin_indirect` | Bilirubin, indirect | Indirect Bilirubin, Bilirubin Indirect, Unconjugated Bilirubin, Bilirubin- Indirect, serum | mg/dL |
| `total_protein` | Total protein | Total Protein, Serum Protein, Proteins, Total, PROTEIN - TOTAL, Proteins, Serum, Total serum protein | g/dL |
| `albumin` | Albumin | Albumin, Serum Albumin, S. Albumin, ALBUMIN - SERUM | g/dL |
| `globulin` | Globulin | Globulin, Serum Globulin | g/dL |
| `ag_ratio` | A/G ratio | A/G Ratio, Albumin/Globulin Ratio, A:G Ratio, SERUM ALB/GLOBULIN RATIO, Albumin to Globulin ratio (A/G Ratio) | (none) |
| `aat` | Alpha-1-antitrypsin (AAT) | AAT | (as printed) |
| `fib4` | Liver fibrosis score (FIB-4) | Fibrosis Score, FIB 4 Score, FIB-4 Index, FIB-4, Fibrosis-4 Score | (as printed) |

## Kidney

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `creatinine` | Creatinine | Creatinine, Serum Creatinine, S. Creatinine, CREATININE - SERUM | mg/dL |
| `urea` | Urea | Urea, Blood Urea, Serum Urea, Urea, Serum | mg/dL |
| `bun` | Blood urea nitrogen (BUN) | BUN, Blood Urea Nitrogen, Urea Nitrogen, BUN Urea Nitrogen, Serum, Urea Nitrogen Blood, BUN-Blood Urea Nitrogen | mg/dL |
| `uric_acid` | Uric acid | Uric Acid, Serum Uric Acid, S. Uric Acid, Uric Acid, Serum | mg/dL |
| `egfr` | eGFR | eGFR, Estimated GFR, GFR (estimated), eGFR (CKD-EPI), GFR (GLOMERULAR FILTRATION RATE), ESTIMATED, Glomerular Filtration Rate (male) | mL/min/1.73m2 |
| `cystatin_c` | Cystatin C | Cystatin C, Serum Cystatin C, Cystatin-C | mg/L |
| `bun_creatinine_ratio` | BUN/creatinine ratio | BUN/Creatinine Ratio, BUN:Creatinine, BUN / Sr.CREATININE RATIO, BUN/Creat Ratio | (none) |
| `urea_creatinine_ratio` | Urea/creatinine ratio | UREA / SR.CREATININE RATIO, Urea to Creatinine Ratio | (as printed) |

## Cholesterol

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `cholesterol_total` | Total cholesterol | Total Cholesterol, Cholesterol, Total, Serum Cholesterol, Cholesterol, Cholesterol-Total, Serum | mg/dL |
| `hdl` | HDL cholesterol | HDL, HDL Cholesterol, HDL-C, High Density Lipoprotein, HDL Cholesterol Direct | mg/dL |
| `ldl` | LDL cholesterol | LDL, LDL Cholesterol, LDL-C, Low Density Lipoprotein, LDL Cholesterol Direct, LDL (calculated), LDL Cholesterol - Calculated, Cholesterol LDL, Ldl Cholesterol - Serum (Direct LDL) | mg/dL |
| `vldl` | VLDL cholesterol | VLDL, VLDL Cholesterol, Very Low Density Lipoprotein, VLDL Cholesterol,Calculated | mg/dL |
| `non_hdl` | Non-HDL cholesterol | Non-HDL Cholesterol, Non HDL Cholesterol, Non-HDL-C, Non - HDL Cholesterol, Serum | mg/dL |
| `triglycerides` | Triglycerides | Triglycerides, TG, Serum Triglycerides, Triglyceride, Triglycerides, Serum | mg/dL |
| `chol_hdl_ratio` | Total cholesterol/HDL ratio | Cholesterol/HDL Ratio, TC/HDL Ratio, Total Cholesterol/HDL Ratio, CHOL/HDL Ratio, TC/ HDL CHOLESTEROL RATIO, Cholesterol / HDL | (none) |
| `ldl_hdl_ratio` | LDL/HDL ratio | LDL/HDL Ratio, LDL:HDL | (none) |
| `total_lipid` | Total lipids | Total Lipid, Total Lipids, Lipid Total, Serum Total Lipids | mg/dL |
| `tg_hdl_ratio` | Triglyceride/HDL ratio | TRIG / HDL RATIO, TG/HDL Ratio, Triglycerides/HDL Ratio | (as printed) |
| `hdl_ldl_ratio` | HDL/LDL ratio | HDL / LDL Cholesterol Ratio, HDL:LDL | (as printed) |

## Heart

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `homocysteine` | Homocysteine | Homocysteine, Serum Homocysteine | umol/L |
| `lipoprotein_a` | Lipoprotein(a) | Lipoprotein(a), Lp(a), Lipoprotein a, LIPOPROTEIN (A) [LP(A)], Lipo Protien a (LPa) | mg/dL |
| `apo_b` | Apolipoprotein B | Apolipoprotein B, Apo B, ApoB, Apolipo-B, Apolipoprotein (Apo B) | mg/dL |
| `apo_a1` | Apolipoprotein A1 | Apolipoprotein A1, Apo A1, ApoA1, Apolipo-A1, Apolipoprotein (Apo A1) | mg/dL |
| `apo_b_a1_ratio` | Apo B/Apo A1 ratio | Apo B/Apo A1 Ratio, Apo B / Apo A1 Ratio, ApoB/ApoA1, Apo B/A1, Apolipoprotein B/A1 Ratio | (none) |
| `lp_pla2` | Lp-PLA2 |  | (as printed) |
| `troponin_i` | Troponin I (high sensitivity) | TROPONIN I HEART ATTACK RISK, High Sensitivity Troponin I, Troponin I Quantitative Test, High Sensitive Troponin-I, hs-Troponin I | (as printed) |
| `nt_probnp` | NT-proBNP | N-terminal pro B Type Natriuretic Peptide (NT-pro BNP) | (as printed) |
| `ck_mb` | CK-MB | Creatine Phosphokinase -MB (CKMB/CPKMB), CPK-MB | (as printed) |

## Blood sugar

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `glucose_fasting` | Glucose, fasting | Fasting Blood Sugar, FBS, Glucose Fasting, Fasting Plasma Glucose, FPG, Blood Sugar Fasting, Blood Glucose Fasting, Fbs-fasting Blood Sugar (glucose), Glucose, Fasting, Plasma | mg/dL |
| `glucose_pp` | Glucose, after meal (PP) | Post Prandial Blood Sugar, PPBS, Glucose PP, Blood Sugar PP, Postprandial Glucose, 2 hr PP Glucose, GLUCOSE, POST PRANDIAL (PP), 2 HOURS (POST MEAL) | mg/dL |
| `glucose_random` | Glucose, random | Random Blood Sugar, RBS, Glucose Random, Random Plasma Glucose, GLUCOSE, RANDOM (R), PLASMA | mg/dL |
| `hba1c` | HbA1c | HbA1c, Glycated Haemoglobin, Glycosylated Hemoglobin, A1c, Glycated Hemoglobin, HbA1C- Glycated Haemoglobin, HBA1C, GLYCATED HEMOGLOBIN, HbA1c (GLYCOSYLATED HEMOGLOBIN), BLOOD | % |
| `eag` | Estimated average glucose | Estimated Average Glucose, eAG, Mean Blood Glucose, Average Blood Glucose | mg/dL |
| `insulin_fasting` | Insulin, fasting | Fasting Insulin, Insulin Fasting, Serum Insulin, Insulin, Fasting Serum | uIU/mL |
| `homa_ir` | HOMA-IR | HOMA-IR, HOMA IR, Insulin Resistance Index, HOMA INSULIN RESISTANCE INDEX | (none) |
| `fructosamine` | Fructosamine |  | (as printed) |
| `blood_ketone` | Blood ketone (beta-hydroxybutyrate) | D3 Hydroxybutarate (Ketone), Beta hydroxy butyrate | (as printed) |
| `quicki` | Insulin sensitivity index (QUICKI) | Quantitative insulin sensitivity index (QUICKI), QUICKI | (as printed) |
| `homa_b` | Beta cell function (HOMA-B) | HOMA-B, HOMA2 %B | (as printed) |
| `homa_s` | Insulin sensitivity (HOMA %S) | HOMA %S, HOMA2 %S | (as printed) |
| `c_peptide` | C-peptide | C-peptide, fasting, C Peptide Fasting Test | (as printed) |

## Thyroid

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `tsh` | TSH | TSH, Thyroid Stimulating Hormone, TSH Ultrasensitive, TSH 3rd Generation, TSH 3rd Generation Ultrasensitive | uIU/mL |
| `t3` | T3, total | T3, Total T3, Triiodothyronine, T3 Total, TOTAL TRIIODOTHYRONINE (T3), T3, Total Tri Iodothyronine | ng/dL |
| `t4` | T4, total | T4, Total T4, Thyroxine, T4 Total, TOTAL THYROXINE (T4), T4, Total Thyroxine | ug/dL |
| `free_t3` | Free T3 | Free T3, FT3, Free Triiodothyronine | pg/mL |
| `free_t4` | Free T4 | Free T4, FT4, Free Thyroxine | ng/dL |
| `anti_tpo` | Anti-TPO antibodies | Anti TPO, Anti-TPO, Thyroid Peroxidase Antibodies, TPO Antibody, Anti Thyroid Peroxidase Antibodies (TPO), ANTI THYROID PEROXIDASE ANTIBODY, (ANTI TPO), SERUM | IU/mL |
| `anti_tg` | Anti-thyroglobulin antibody (anti-Tg) | Anti-thyroglobulin antibodies (anti-TG), ATG, Anti TG, ANTI THYROGLOBULIN ANTIBODY (ANTI - Tg), SERUM | (as printed) |
| `thyroglobulin` | Thyroglobulin |  | (as printed) |
| `calcitonin` | Calcitonin |  | (as printed) |

## Blood count

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `hemoglobin` | Haemoglobin | Hemoglobin, Haemoglobin, Hb, HGB, Hemoglobin Hb | g/dL |
| `rbc` | Red blood cells (RBC) | RBC, RBC Count, Red Blood Cell Count, Total RBC Count, Erythrocytes, TOTAL RBC, Red Blood Cells – Blood, Erythrocyte (RBC) Count | 10^6/uL |
| `hematocrit` | PCV (haematocrit) | PCV, Hematocrit, Haematocrit, HCT, Packed Cell Volume | % |
| `mcv` | MCV | MCV, Mean Corpuscular Volume | fL |
| `mch` | MCH | MCH, Mean Corpuscular Hemoglobin | pg |
| `mchc` | MCHC | MCHC, Mean Corpuscular Hemoglobin Concentration, MEAN CORP.HEMO.CONC (MCHC) | g/dL |
| `rdw` | RDW | RDW, RDW-CV, Red Cell Distribution Width | % |
| `rdw_sd` | RDW-SD | RDW-SD, RDW SD, Red Cell Distribution Width - SD | fL |
| `wbc` | White blood cells (WBC) | WBC, TLC, Total Leucocyte Count, Total WBC Count, White Blood Cell Count, Leukocytes, TOTAL LEUCOCYTES COUNT (WBC), WBC-Total Counts Leucocytes, Total Leukocyte Count (TLC), Total White Blood Cell | 10^3/uL |
| `neutrophils` | Neutrophils | Neutrophils, Polymorphs, Segmented Neutrophils, Polymorph | % |
| `lymphocytes` | Lymphocytes | Lymphocytes, LYMPHOCYTE | % |
| `monocytes` | Monocytes | Monocytes, Monocyte | % |
| `eosinophils` | Eosinophils | Eosinophils, Eosinophil | % |
| `basophils` | Basophils | Basophils, Basophil | % |
| `neutrophils_abs` | Neutrophils, absolute | Absolute Neutrophil Count, ANC, Neutrophils Absolute, NEUTROPHILS - ABSOLUTE COUNT, Absolute Neutrophil Count, Blood, Absolute Neutrophils Count, Neutrophils Abs | 10^3/uL |
| `lymphocytes_abs` | Lymphocytes, absolute | Absolute Lymphocyte Count, ALC, Lymphocytes Absolute, LYMPHOCYTES - ABSOLUTE COUNT, Absolute Lymphocyte Count, Blood, Lymphocytes Abs | 10^3/uL |
| `monocytes_abs` | Monocytes, absolute | Absolute Monocyte Count, Monocytes Absolute, MONOCYTES - ABSOLUTE COUNT, Absolute Monocyte Count, Blood, Monocytes Abs, Absolute Monocytes Count | 10^3/uL |
| `eosinophils_abs` | Eosinophils, absolute | Absolute Eosinophil Count, AEC, Eosinophils Absolute, EOSINOPHILS - ABSOLUTE COUNT, Absolute Eosinophil Count, Blood, Eosinophils Abs | 10^3/uL |
| `basophils_abs` | Basophils, absolute | Absolute Basophil Count, Basophils Absolute, BASOPHILS - ABSOLUTE COUNT, Absolute Basophils Count, Blood, Basophils Abs | 10^3/uL |
| `platelets` | Platelets | Platelet Count, Platelets, PLT, Thrombocytes, Platelet Count Thrombocyte count | 10^3/uL |
| `mpv` | MPV | MPV, Mean Platelet Volume, MPV Mean Platelet Volume | fL |
| `pdw` | PDW | PDW, Platelet Distribution Width, PDW Platelet Distribution Width | fL |
| `esr` | ESR | ESR, Erythrocyte Sedimentation Rate, ESR (Westergren), ESR Automated, ESR - Erythrocyte Sedimentation Rate | mm/hr |
| `ig_abs` | Immature granulocytes (IG), absolute | IMMATURE GRANULOCYTES (IG) | (as printed) |
| `ig_pct` | Immature granulocyte percentage (IG%) | Immature Granulocyte Percentage, IG Percentage, IG% | (as printed) |
| `nrbc` | Nucleated red blood cells (NRBC) | NRBC, Nucleated Red Blood Cells (NRBCs) per 100 WBC, Nucleated Rbcs, Nucleated Red Blood Cell (NRBC) | (as printed) |
| `nrbc_pct` | Nucleated red blood cells percentage | NRBC Percentage, Nucleated RBC Percentage, Nucleated Red Blood Cells Percentage | (as printed) |
| `plateletcrit` | Plateletcrit (PCT) | PCT | (as printed) |
| `p_lcr` | Platelet large cell ratio (P-LCR) | PLATELET TO LARGE CELL RATIO (PLCR), P - LCR | (as printed) |
| `p_lcc` | Platelet large cell count (P-LCC) | P - LCC | (as printed) |
| `mentzer_index` | Mentzer index | MENTZER INDEX9MCV/RCC | (as printed) |
| `rdwi` | RDW index (RDWI) | RED CELL DISTRIBUTION WIDTH INDEX (RDWI), RDWI | (as printed) |
| `gk_index` | Green and King index (GK index) | GK Index | (as printed) |
| `nlr` | Neutrophil/lymphocyte ratio (NLR) | NLR, Neutrophil to Lymphocyte Ratio | (as printed) |
| `corrected_tlc` | Corrected TLC | Corrected Total Leucocyte Count (Corrected TLC) | (as printed) |
| `metamyelocytes` | Metamyelocytes | Metamyelocyte | (as printed) |
| `myelocytes` | Myelocytes |  | (as printed) |
| `promyelocytes` | Promyelocytes |  | (as printed) |
| `blasts` | Blasts |  | (as printed) |
| `band_cells` | Band cells | Bands | (as printed) |
| `prolymphocytes` | Prolymphocytes |  | (as printed) |
| `atypical_cells` | Atypical cells |  | (as printed) |
| `peripheral_smear` | Peripheral blood smear | Peripheral Smear, Peripheral Blood Smear Test, Peripheral Smear Examination, Peripheral Smear Impression | (as printed) |
| `rbc_morphology` | RBC morphology | Red Cell Morphology | (as printed) |
| `wbc_morphology` | WBC morphology | White Cell Morphology | (as printed) |
| `platelet_morphology` | Platelet morphology |  | (as printed) |

## Vitamins and minerals

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `vitamin_d` | Vitamin D (25-OH) | Vitamin D, 25-OH Vitamin D, 25 Hydroxy Vitamin D, Vitamin D Total, Vitamin D Total-25 Hydroxy, Vitamin D 25 Hydroxy, VITAMIN D, 25 - HYDROXY, SERUM, 25 Hydroxy (OH) Vit D | ng/mL |
| `vitamin_b12` | Vitamin B12 | Vitamin B12, Cyanocobalamin, B12, Cobalamin, Vitamin B12 Cyanocobalamin, Vitamin B12 level | pg/mL |
| `folate` | Folate (folic acid) | Folate, Folic Acid, Serum Folate, VITAMIN B9/FOLIC ACID, Folic Acid / Folate (Vitamin B9), FOLATE (FOLIC ACID), SERUM, Vitamin B9 | ng/mL |
| `iron` | Iron | Iron, Serum Iron, S. Iron, Iron, Serum | ug/dL |
| `ferritin` | Ferritin | Ferritin, Serum Ferritin | ng/mL |
| `tibc` | TIBC | TIBC, Total Iron Binding Capacity | ug/dL |
| `transferrin_saturation` | Transferrin saturation | Transferrin Saturation, % Saturation, Iron Saturation, TSAT | % |
| `copper` | Copper | Copper, Serum Copper, Cu | ug/dL |
| `zinc` | Zinc | Zinc, Serum Zinc, Zn | ug/dL |
| `uibc` | UIBC (unsaturated iron binding capacity) | Unsaturated iron binding capacity (UIBC), UNSAT.IRON-BINDING CAPACITY (UIBC), UIBC, Serum, Unbound Iron Binding Capacity (UIBC) | (as printed) |
| `transferrin` | Transferrin |  | (as printed) |
| `vitamin_a` | Vitamin A | Vitamin A (Retinol) Test, Retinol | (as printed) |
| `vitamin_b1` | Vitamin B1 (thiamine) | VITAMIN B1/THIAMIN, Thiamine | (as printed) |
| `vitamin_b2` | Vitamin B2 (riboflavin) | Riboflavin | (as printed) |
| `vitamin_b3` | Vitamin B3 (niacin) | VITAMIN B3/NICOTINIC ACID, Nicotinic Acid, Niacin | (as printed) |
| `vitamin_b5` | Vitamin B5 (pantothenic acid) | VITAMIN B5/PANTOTHENIC, Pantothenic Acid | (as printed) |
| `vitamin_b6` | Vitamin B6 | VITAMIN B6/PYRIDOXAL - 5 - PHOSPHATE, Vitamin B6 (Pyridoxine) Test, Pyridoxal 5 Phosphate, Pyridoxine | (as printed) |
| `vitamin_b7` | Vitamin B7 (biotin) | Biotin | (as printed) |
| `vitamin_c` | Vitamin C |  | (as printed) |
| `vitamin_e` | Vitamin E | Tocopherol | (as printed) |
| `vitamin_k` | Vitamin K | Vitamin K1 (Phylloquinone) Test, Vitamin K1 | (as printed) |
| `vitamin_d2` | Vitamin D2 | 25-OH Vitamin D2 | (as printed) |
| `vitamin_d3` | Vitamin D3 | 25-OH Vitamin D3 | (as printed) |

## Salts (electrolytes)

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `sodium` | Sodium | Sodium, Na, Na+, Serum Sodium, Sodium, Serum | mmol/L |
| `potassium` | Potassium | Potassium, K, K+, Serum Potassium, Potassium, Serum | mmol/L |
| `chloride` | Chloride | Chloride, Cl, Cl-, Serum Chloride, Chlorides, Serum, Chlorides, Chloride, Serum | mmol/L |
| `bicarbonate` | Bicarbonate | Bicarbonate, HCO3, Total CO2, Bicarbonate, Serum | mmol/L |
| `calcium` | Calcium | Calcium, Serum Calcium, Ca, Total Calcium, Calcium Total, Serum, Calcium, Total | mg/dL |
| `phosphorus` | Phosphorus | Phosphorus, Phosphate, Inorganic Phosphorus, Serum Phosphorus, Phosphorus-Inorganic, Serum, Phosphorous, PHOSPHORUS, INORGANIC | mg/dL |
| `magnesium` | Magnesium | Magnesium, Serum Magnesium, Mg, Magnesium, Serum | mg/dL |

## Inflammation

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `crp` | CRP | CRP, C-Reactive Protein, C Reactive Protein, CRP (C Reactive Protein) Quantitative, C-Reactive Protein (CRP), Quantitative, CRP - C Reactive Protein, CRP, SERUM | mg/L |
| `hs_crp` | hs-CRP | hs-CRP, hsCRP, High Sensitivity CRP, High Sensitive C-Reactive Protein, HIGH SENSITIVITY C-REACTIVE PROTEIN (HS-CRP), HsCRP High Sensitivity CRP, CARDIO C-REACTIVE PROTEIN (hsCRP), SERUM, C-REACTIVE PROTEIN, CARDIO | mg/L |
| `il6` | Interleukin 6 (IL-6) | IL6 | (as printed) |

## Urine

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `urine_colour` | Urine colour | Colour, Color, Urine Colour | (none) |
| `urine_appearance` | Urine appearance | Appearance, Clarity, Transparency | (none) |
| `urine_ph` | Urine pH | pH, Reaction (pH), Urine pH, Reaction, pH Urine | (none) |
| `urine_sg` | Urine specific gravity | Specific Gravity, Sp. Gravity, SG | (none) |
| `urine_protein` | Urine protein | Protein, Albumin (Urine), Urine Protein, Urine Albumin, URINARY PROTEIN | (none) |
| `urine_glucose` | Urine glucose | Glucose (Urine), Urine Sugar, Urine Glucose, Sugar, URINARY GLUCOSE | (none) |
| `urine_ketones` | Urine ketones | Ketones, Ketone Bodies, Acetone, URINE KETONE | (none) |
| `urine_bilirubin` | Urine bilirubin | Bilirubin (Urine), Urine Bilirubin, Bile Pigments, URINARY BILIRUBIN | (none) |
| `urine_urobilinogen` | Urine urobilinogen | Urobilinogen | (none) |
| `urine_blood` | Urine blood | Blood (Urine), Occult Blood, Haemoglobin (Urine) | (none) |
| `urine_nitrite` | Urine nitrite | Nitrite, Nitrites, Nitrate | (none) |
| `urine_leukocytes` | Urine leukocyte esterase | Leukocyte Esterase, Leucocytes (Urine), Leucocyte Esterase, Urinary Leucocyte Esterase | (none) |
| `urine_pus_cells` | Urine pus cells | Pus Cells, Pus Cells (WBC), WBC (Urine), Leucocytes/hpf, URINARY LEUCOCYTES (PUS CELLS), Pus Cell (WBCs) | /hpf |
| `urine_rbc` | Urine red cells | RBC (Urine), Red Blood Cells (Urine), Erythrocytes/hpf | /hpf |
| `urine_epithelial` | Urine epithelial cells | Epithelial Cells, Squamous Epithelial Cells | /hpf |
| `urine_casts` | Urine casts | Casts, Cast | (none) |
| `urine_crystals` | Urine crystals | Crystals | (none) |
| `urine_microalbumin` | Urine microalbumin | Microalbumin, Urine Microalbumin, URINARY MICROALBUMIN, Spot Urine Microalbumin | mg/L |
| `urine_acr` | Urine albumin/creatinine ratio | ACR, Albumin Creatinine Ratio, Microalbumin/Creatinine Ratio, UACR, URI. ALBUMIN/CREATININE RATIO (UA/C), Microalbumin Creatinine Ratio, Urine, Urine ACR | mg/g |
| `urine_creatinine` | Urine creatinine | CREATININE - URINE | (as printed) |
| `urine_volume` | Urine volume | Volume - Urine | (as printed) |
| `urine_volume_24h` | Urine volume, 24 hr | Volume, 24hrs Urine | (as printed) |
| `urine_microalbumin_24h` | Microalbumin, 24 hr urine | Microalbumin, 24hrs Urine | (as printed) |
| `urine_volume_12h` | Urine volume, 12 hr | Volume, 12hrs Urine | (as printed) |
| `urine_albumin_12h` | Albumin, 12 hr urine | Albumin, 12hrs Urine | (as printed) |
| `urine_bacteria` | Urine bacteria | BACTERIA | (as printed) |
| `urine_bacteria_rods` | Urine bacteria, rods | Bacteria Rod | (as printed) |
| `urine_bacteria_cocci` | Urine bacteria, cocci | Bacteria cocci | (as printed) |
| `urine_yeast` | Urine yeast cells | YEAST, Yeast Cells | (as printed) |
| `urine_amorphous` | Urine amorphous deposits | Amorphous Deposits | (as printed) |
| `urine_deposit` | Urine deposit |  | (as printed) |
| `urine_parasites` | Urine parasites | Urine parasites / protozoa | (as printed) |
| `urine_mucus` | Urine mucus | MUCUS | (as printed) |
| `urine_bile_salts` | Urine bile salts | BILE SALT, Bile salts | (as printed) |
| `urine_ascorbic_acid` | Urine ascorbic acid | Ascorbic Acid | (as printed) |
| `urine_dysmorphic_rbc` | Dysmorphic red cells (urine) | Dysmorphic Red Blood Cells | (as printed) |
| `urine_trichomonas` | Trichomonas vaginalis (urine) |  | (as printed) |
| `urine_cr_calcium_oxalate_monohydrate` | Urine calcium oxalate monohydrate crystals | Calcium oxalate monohydrate crystals | (as printed) |
| `urine_cr_calcium_oxalate_dihydrate` | Urine calcium oxalate dihydrate crystals | Calcium oxalate dihydrate crystals | (as printed) |
| `urine_cr_triple_phosphate` | Urine triple phosphate crystals | Triple Phosphate crystals | (as printed) |
| `urine_cr_uric_acid` | Urine uric acid crystals | Uric acid crystals | (as printed) |
| `urine_cr_calcium_phosphate` | Urine calcium phosphate crystals | Calcium Phosphate, Calcium Phosphate Crystals | (as printed) |
| `urine_cr_cystine` | Urine cystine crystals | Cystine crystals | (as printed) |
| `urine_cr_leucine` | Urine leucine crystals | Leucine crystals | (as printed) |
| `urine_cr_tyrosine` | Urine tyrosine crystals | Tyrosine crystals | (as printed) |
| `urine_cr_amorphous_urates` | Urine amorphous urates crystals | Amorphous urates crystals | (as printed) |
| `urine_cr_amorphous_phosphate` | Urine amorphous phosphate crystals | Amorphous phosphate crystals | (as printed) |
| `urine_cast_hyaline` | Urine hyaline casts | Hyaline casts | (as printed) |
| `urine_cast_hyaline_granular` | Urine hyaline-granular casts | Hyaline-Granular casts | (as printed) |
| `urine_cast_granular` | Urine granular casts | Granular casts | (as printed) |
| `urine_cast_rbc` | Urine RBC casts | RBC casts | (as printed) |
| `urine_cast_wbc` | Urine WBC casts | WBC casts | (as printed) |
| `urine_cast_fatty` | Urine fatty casts | Fatty casts | (as printed) |
| `urine_cast_waxy` | Urine waxy casts | Waxy casts | (as printed) |
| `urine_cast_microorganism` | Urine microorganism casts | Microorganism Casts | (as printed) |

## Hormones

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `testosterone` | Testosterone, total | Testosterone, Total Testosterone, Serum Testosterone | ng/dL |
| `prolactin` | Prolactin | Prolactin, PRL, Serum Prolactin | ng/mL |
| `cortisol` | Cortisol | Cortisol, Serum Cortisol, Cortisol (Morning), CORTISOL, MORNING, SERUM, Cortisol,am, Cortisol, Serum (8AM), Morning Serum Cortisol | ug/dL |
| `lh` | LH | LH, Luteinizing Hormone, LUTEINISING HORMONE (LH) | mIU/mL |
| `fsh` | FSH | FSH, Follicle Stimulating Hormone, Follicle Simulating Hormone (FSH) | mIU/mL |
| `estradiol` | Estradiol (E2) | Estradiol, E2, Oestradiol, ESTRADIOL/OESTROGEN (E2), E2 - Estradiol level | pg/mL |
| `free_testosterone` | Free testosterone |  | (as printed) |
| `fai` | Free androgen index | FAI | (as printed) |
| `shbg` | Sex hormone binding globulin (SHBG) | SHBG | (as printed) |
| `dht` | Dihydrotestosterone (DHT) | DHT | (as printed) |
| `amh` | Anti-Mullerian hormone (AMH) | AMH | (as printed) |
| `progesterone` | Progesterone |  | (as printed) |
| `ohp17` | 17-hydroxyprogesterone | 17 OH PROGESTERONE, 17-OHP | (as printed) |
| `androstenedione` | Androstenedione |  | (as printed) |
| `aldosterone` | Aldosterone |  | (as printed) |
| `corticosterone` | Corticosterone |  | (as printed) |
| `deoxycortisol` | 11-deoxycortisol | DEOXYCORTISOL | (as printed) |
| `dhea` | DHEA | DEHYDROEPIANDROSTERONE | (as printed) |
| `dhea_s` | DHEA sulphate (DHEA-S) | DHEAS, DHEA Sulfate | (as printed) |
| `beta_hcg` | Beta hCG | Beta hCG - Total, S. Beta hCG, β-hCG, Human Chorionic Gonadotropin Hormone, HCG Beta Subunit | (as printed) |
| `pth` | Parathyroid hormone (PTH) | Pth (intact), Parathyroid Hormone, Plasma EDTA, Intact PTH | (as printed) |
| `leptin` | Leptin | Leptin, Serum | (as printed) |
| `adiponectin` | Adiponectin | Adiponectin, Serum | (as printed) |

## Pancreas

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `amylase` | Amylase | AMYLASE, SERUM, Serum Amylase, Serum Amylase Test | (as printed) |
| `lipase` | Lipase | Lipase, Serum, Serum Lipase, S. Lipase, Lipase Serum Test | (as printed) |

## Muscle

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `cpk` | CPK (creatine kinase), total | Creatine phosphokinase (CPK), total, Creatine Phosphokinase (CPK), CPK, Total CPK, CK (creatine kinase, CPK), CREATINE KINASE, SERUM, Creatine Kinase, CPK-Creatinine Phospho Kinase | (as printed) |
| `ldh` | LDH (lactate dehydrogenase) | Lactate dehydrogenase (LDH), Lactate Dehydrogenase (LDH), Serum, S. LDH | (as printed) |

## Clotting

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `pt` | Prothrombin time (PT) | Prothrombin time (PT), test, PT, PT Test | (as printed) |
| `pt_control` | Prothrombin time, control | PT Control | (as printed) |
| `inr` | INR | PT INR, International Normalised Ratio, International Normalized Ratio | (as printed) |
| `aptt` | APTT | Activated Partial Thromboplastin Time, PTT | (as printed) |
| `d_dimer` | D-dimer | Fibrin D-dimer | (as printed) |

## Blood group

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `blood_group_abo` | Blood group (ABO) | ABO blood type (A, B, AB, or O), Blood Group Test, Blood Group ABO + Rh, ABO & Rh, ABO Group, ABO blood group, BLOOD GROUP, ABO & RH TYPING AUTOMATED, Blood Group & Rh Type | (as printed) |
| `blood_group_rh` | Rh type | Blood group (Rh typing), Rh factor (positive or negative), Rh Typing | (as printed) |
| `coombs_indirect` | Indirect Coombs test | COOMBS TEST, INDIRECT, SERUM, ICT | (as printed) |

## Haemoglobin types

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `hb_a` | Haemoglobin A (HbA) | Hb Adult, Hemoglobin A, HbA | (as printed) |
| `hb_a2` | Haemoglobin A2 (HbA2) | Hb A2, Hemoglobin A2 | (as printed) |
| `hb_f` | Haemoglobin F (HbF) | Hb F, Hemoglobin F, Foetal Haemoglobin, Fetal Hemoglobin | (as printed) |
| `hb_s` | Haemoglobin S (HbS) | Hemoglobin S, HbS | (as printed) |
| `hb_d` | Haemoglobin D (HbD) | Hemoglobin D, HbD | (as printed) |
| `hb_c` | Haemoglobin C (HbC) | Hemoglobin C, HbC | (as printed) |
| `hb_e_a2` | Haemoglobin E + A2 |  | (as printed) |

## Immunity

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `rf` | Rheumatoid factor (RF) | Rheumatoid Factor (RF), Quantitative, RA test Rheumatoid Arthritis factor, Qualitative, RF (Quantitative), S. RF, Rheumatoid Factor - Quant, RA Factor, RHEUMATOID FACTOR (RA), SERUM, RF Factor (Rheumatoid Factor Quantitative), RA | (as printed) |
| `anti_ccp` | Anti-CCP antibodies | ANTI CCP (ACCP), Anti Cyclic Citrullinated Peptide Antibodies (Anti CCP), CCP Antibody Cyclic Citrullinated Peptide (Serum Chemiluminiscence) | (as printed) |
| `ana` | Antinuclear antibodies (ANA) | ANA IFA, Anti Nuclear Antibody (ANA) by IFA (HEP-2), ANA | (as printed) |
| `c3` | Complement C3 | COMPLEMENT 3 (C3), Complement Protein Concentration (C3), C3 | (as printed) |
| `c4` | Complement C4 | Complement Protein Concentration (C4), C4 | (as printed) |
| `ige_total` | Total IgE | Immunoglobulin E (IgE Total), S. IgE total, IgE Total antibody (Immunoglobulin G), IgE, Serum IgE, IMMUNOGLOBULIN IgE, SERUM, Immunoglobulin IgE | (as printed) |
| `phadiatop` | Phadiatop (allergy screen) | Phadiatop Adult, Allergy Screen - Phadiatop Adult | (as printed) |
| `aso` | Anti-streptolysin O (ASO) | Anti Streptolysin O (ASO), Quantitative, ASO, ASO Titre | (as printed) |

## Infections

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `hbsag` | Hepatitis B surface antigen (HBsAg) | Hepatitis B Surface Antigen (HBsAg), Rapid Card, HBsAg, Hepatitis B Surface Antigen (HbsAg) Serum, Australia Antigen, HEPATITIS B SURFACE ANTIGEN (HBsAg), RAPID SCREENING TEST, SERUM, HBsAg, SERUM | (as printed) |
| `anti_hcv` | Hepatitis C antibody (anti-HCV) | Hepatitis C Antibody (HCV), Rapid Card, ANTI HEPATITIS C VIRUS (ANTI HCV) - TOTAL, Anti HCV, HCV Antibody, HEPATITIS C VIRUS (HCV), RAPID SCREENING TEST, SERUM, HEPATITIS C ANTIBODY (Anti-HCV), SERUM, Hepatitis C Antibodies | (as printed) |
| `hiv` | HIV 1 & 2 | HIV 1 & 2 antibody, HIV Antibody, Rapid Card, HIV I and II, Serum HIV 1&2, HIV, HIV I & II, HIV 1 & 2 screening, HIV 1 & 2 ANTIBODIES SCREENING TEST, SERUM, Hiv 4th Gen Assay (p24ag + Hiv Ab), Hiv - Duo Ultra (p24ag + Hiv Ab), Hiv 1 & 2, Antibodies (test 2), Hiv Screening Final Interpretation, Hiv Screening (4th Generation Assay) | (as printed) |
| `vdrl` | VDRL / RPR (syphilis) | VDRL (syphilis), VDRL Qualitative, Rapid Plasma Reagin (RPR Test), RPR, Syphilis screen (RPR / VDRL), RPR Serum | (as printed) |
| `rpr_titre` | RPR titre | RPR -in-Dilution | (as printed) |
| `dengue_ns1` | Dengue NS1 antigen | DENGUE NS1 ANTIGEN - ELISA, NS1 Antigen | (as printed) |
| `dengue_igg` | Dengue IgG | DENGUE-IGG - ELISA | (as printed) |
| `dengue_igm` | Dengue IgM | DENGUE-IGM - ELISA | (as printed) |
| `chikungunya_igm` | Chikungunya IgM |  | (as printed) |
| `malaria_pf` | Malaria antigen, P. falciparum | PLASMODIUM FALCIPARUM | (as printed) |
| `malaria_pv` | Malaria antigen, P. vivax | PLASMODIUM VIVAX | (as printed) |
| `malaria_ag` | Malaria antigen (rapid) | Serum Malarial Antigen, Malarial Antigen, MP Ag (Rapid), Malaria Ag (Rapid), Malarial Ag - Rapid | (as printed) |
| `malaria_smear` | Malarial parasite (smear) | Smear for Malarial Parasite, MP Smear | (as printed) |
| `typhoid_igg` | Typhoid IgG |  | (as printed) |
| `typhoid_igm` | Typhoid IgM |  | (as printed) |
| `typhidot` | Typhidot | Typhidot Test | (as printed) |
| `widal` | Widal test | Widal, S. Widal - Slide | (as printed) |
| `widal_o` | Widal: S. Typhi O | Typhi O, S. Typhi O | (as printed) |
| `widal_h` | Widal: S. Typhi H | Typhi H, S. Typhi H | (as printed) |
| `widal_ah` | Widal: S. Paratyphi AH | Typhi AH, S. Paratyphi AH | (as printed) |
| `widal_bh` | Widal: S. Paratyphi BH | Typhi BH, S. Paratyphi BH | (as printed) |
| `blood_culture` | Blood culture | Blood Culture Test | (as printed) |
| `urine_culture` | Urine culture | Urine Culture Test | (as printed) |

## Tumour markers

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `psa` | PSA, total | PSA, Total PSA, Prostate Specific Antigen, PSA-total Prostate Specific Antigen, Total | ng/mL |
| `cea` | CEA (carcinoembryonic antigen) | Carcinoembryonic antigen (CEA), Carcinoembryonic Antigen (CEA) Test, CARCINO EMBRYONIC ANTIGEN, SERUM, CEA-Carcino Embryonic Antigen,Serum | (as printed) |
| `ca19_9` | CA 19-9 | CA-19.9, Serum | (as printed) |
| `ca125` | CA 125 | CA 125 Test, CA-125, Serum, OVARIAN CANCER MARKER, SERUM | (as printed) |
| `ca15_3` | CA 15-3 |  | (as printed) |
| `afp` | AFP (alpha-fetoprotein) | Alpha-fetoprotein (AFP), AFP (Alpha-fetoprotein) Test, AFP (ALPHA FETOPROTEIN), TUMOR MARKER, SERUM | (as printed) |
| `psa_free` | PSA, free | Free PSA | (as printed) |
| `psa_free_pct` | PSA, percent free | Percent Free PSA, PSA Percent Free, Free to Total PSA Ratio, PSA Free/Total Ratio | (as printed) |

## Toxic elements

| Key | Test | Names labs print | Chart unit |
|---|---|---|---|
| `silver` | Silver | Silver, Blood | (as printed) |
| `aluminium` | Aluminium | Aluminium, Blood, Aluminum | (as printed) |
| `arsenic` | Arsenic | Arsenic, Blood | (as printed) |
| `barium` | Barium | Barium, Blood | (as printed) |
| `beryllium` | Beryllium | Beryllium, Blood | (as printed) |
| `bismuth` | Bismuth | Bismuth, Blood | (as printed) |
| `cadmium` | Cadmium | Cadmium, Blood | (as printed) |
| `cobalt` | Cobalt | Cobalt, Blood | (as printed) |
| `chromium` | Chromium | Chromium, Blood | (as printed) |
| `caesium` | Caesium | Caesium, Blood, Cesium | (as printed) |
| `mercury` | Mercury | Mercury, Blood | (as printed) |
| `manganese` | Manganese | Manganese, Blood | (as printed) |
| `molybdenum` | Molybdenum | Molybdenum, Blood | (as printed) |
| `nickel` | Nickel | Nickel, Blood | (as printed) |
| `lead` | Lead | Lead, Blood | (as printed) |
| `antimony` | Antimony | Antimony, Blood | (as printed) |
| `selenium` | Selenium | Selenium, Blood | (as printed) |
| `tin` | Tin | Tin, Blood | (as printed) |
| `strontium` | Strontium | Strontium, Blood | (as printed) |
| `thallium` | Thallium | Thallium, Blood | (as printed) |
| `uranium` | Uranium | Uranium, Blood | (as printed) |
| `vanadium` | Vanadium | Vanadium, Blood | (as printed) |

## Other tests

Use `other` for any test not listed above, with `name` exactly as printed.
