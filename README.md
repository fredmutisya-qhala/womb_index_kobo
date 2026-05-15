# WOMB Index Questionnaire Column-Name Comparison README

## Files compared

- Sierra Leone: `WOMB Index Questionnaire Phase 1- Sierra Leone version 1.9(1).xlsx`
- Nigeria: `WOMB Index Questionnaire Phase 1- Nigeria version 1.7.xlsx`

## Purpose

These two XLSForms are intended to be mirror questionnaires. This README documents the respondent-data column names and XLSForm structure so backend engineers can merge records safely without relying on row order.

## Executive summary

| Metric | Count |
|---|---:|
| Sierra Leone survey field names | 376 |
| Nigeria survey field names | 380 |
| Exact shared survey field names | 370 |
| Sierra Leone-only survey field names | 6 |
| Nigeria-only survey field names | 10 |

Most field names are identical. The main merge risk is concentrated in **Section A**, **Section B**, and one field in **Section D**.

## Group-level comparison

| Group | SL count | Nigeria count | Exact shared | SL-only | Nigeria-only | Interpretation |
|---|---:|---:|---:|---:|---:|---|
| A | 25 | 25 | 20 | 5 | 5 | Requires review before merging; country-specific or renamed fields present. |
| B | 38 | 42 | 38 | 0 | 4 | Requires review before merging; country-specific or renamed fields present. |
| C | 23 | 23 | 23 | 0 | 0 | Mirror match by exact column names. |
| D | 22 | 22 | 21 | 1 | 1 | Requires review before merging; country-specific or renamed fields present. |
| E | 16 | 16 | 16 | 0 | 0 | Mirror match by exact column names. |
| F | 9 | 9 | 9 | 0 | 0 | Mirror match by exact column names. |
| G | 13 | 13 | 13 | 0 | 0 | Mirror match by exact column names. |
| H | 11 | 11 | 11 | 0 | 0 | Mirror match by exact column names. |
| I | 6 | 6 | 6 | 0 | 0 | Mirror match by exact column names. |
| J | 16 | 16 | 16 | 0 | 0 | Mirror match by exact column names. |
| L | 98 | 98 | 98 | 0 | 0 | Mirror match by exact column names. |
| M | 8 | 8 | 8 | 0 | 0 | Mirror match by exact column names. |
| N | 86 | 86 | 86 | 0 | 0 | Mirror match by exact column names. |
| Metadata/Cover | 5 | 5 | 5 | 0 | 0 | Mirror match by exact column names. |

## Sierra Leone-only survey field names

| Group | Row | Field name | Type | Label |
|---|---:|---|---|---|
| A | 22 | `enumerator_code` | select_one enumerator_code | A7 Interviewer / Enumerator code |
| A | 25 | `A9c_Participant_s_phone_number` | text | A9c Participant's phone number |
| A | 26 | `district_name` | select_one sierra_leone_district | A10 District |
| A | 27 | `A11_How_many_languages_can_you` | select_multiple dj7oq55 | A11 How many languages can you speak(select more than one if indicated) |
| A | 29 | `language_interview` | select_one interview_language | A11a Language of interview |
| D | 117 | `If_Other_specify_001` | text | If Other specify |

## Nigeria-only survey field names

| Group | Row | Field name | Type | Label |
|---|---:|---|---|---|
| A | 22 | `A7_Interviewer_Enumerator_code` | text | A7 Interviewer / Enumerator code |
| A | 25 | `A10_State_of_residence` | select_one fj1ea58 | A10 State of interview |
| A | 27 | `A_11_How_many_langua_han_one_if_indicated` | select_multiple rt6hx75 | A 11 How many languages can you speak(select more than one if indicated) |
| A | 28 | `If_other_specify_001` | text | If other, specify |
| A | 29 | `A11a_Language_of_interview` | select_one xp9rh86 | A11a Language of interview |
| B | 63 | `B2_6a_State_of_primary_residen` | select_one wg1vl51 | B2.6a State of primary residence |
| B | 64 | `If_other_specify_002` | text | If other, specify |
| B | 65 | `B2_6b_Senatorial_district` | text | B2.6b Senatorial district |
| B | 66 | `B2_6c_Local_Government_Authority` | text | B2.6c Local Government Authority |
| D | 121 | `If_Other_specify_003` | text | If Other specify |

## Backend merge guidance

1. Use the exact shared field names as canonical backend columns.
2. Do not merge by XLSForm row order; Nigeria has extra geography fields that shift subsequent positions.
3. Keep country-specific geography fields mapped explicitly:
   - Sierra Leone uses `district_name`.
   - Nigeria uses state, senatorial district, and LGA fields.
4. Review generic `If_other_specify` fields because suffix differences can cause conflicts.
5. Treat translation columns, such as Krio labels/hints/media in the Sierra Leone XLSForm, as form metadata rather than respondent data columns.
6. For future versions, use semantic names for all “other specify” fields to reduce ambiguity.

## Workbook guide

The accompanying Excel workbook contains:

- `README`: high-level summary and instructions.
- `Summary_by_Group`: mismatch counts by group/section.
- `Field_Comparison`: full row-level comparison of every survey field.
- `SL_Data_Dictionary`: Sierra Leone field dictionary.
- `NG_Data_Dictionary`: Nigeria field dictionary.
- `XLSForm_Structure`: comparison of XLSForm sheet headers.
- `Choices_Comparison`: comparison of choice list names and choice codes.
- `Backend_Action_Log`: recommended engineering and form-owner actions.
