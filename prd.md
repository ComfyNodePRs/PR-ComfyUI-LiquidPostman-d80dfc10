# PRD — Liquid Postman (Gemini Image) for ComfyUI 0.14.1

> **CLAUDE CODE PROMPT (COPY THIS TO CLAUDE CODE VERBATIM)**
>
> You are implementing a ComfyUI custom node per the PRD below. Follow it strictly.  
> Requirements:
> - Implement the node in `nodes/liquid_postman.py` with class `LiquidPostmanGeminiImage`
> - Match official Nano Banana Pro inputs (8 inputs), then add the custom inputs
> - Use Gemini REST `generateContent` and Files API upload
> - Add `search_grounding` toggle
> - Accept PDF/DOCX paths via `files` string (newline or comma separated)
> - Return both IMAGE and TEXT outputs (empty text if IMAGE only)
> - Provide robust error messages
> - Use requests + Pillow only  
> Output deliverable: updated repo structure and code files listed in this PRD.

---

## 1) Environment & Targets

- **ComfyUI:** 0.14.1  
- **Python:** 3.12.11  
- **OS:** Windows  
- **Gemini API:** REST (`generateContent`)  
- **Model default:** `gemini-3-pro-image-preview`  
- **Node file:** `nodes/liquid_postman.py`  
- **Node class:** `LiquidPostmanGeminiImage`  
- **Display name:** `Liquid Postman (Gemini Image)`  
- **Category:** `google/gemini`

---

## 2) Official Input Parity (Confirmed)

From the exported Nano Banana Pro workflow JSON, the official node (`GeminiImage2Node`) has these inputs:

1. `prompt`
2. `model`
3. `seed`
4. `aspect_ratio`
5. `resolution`
6. `response_modalities`
7. `system_prompt`
8. `images`

**No `files` input**  
**No `control_after_generate`**

**Therefore:** The new node must mirror **exactly** these 8 inputs (names must match).

---

## 3) Additional Required Inputs (Custom)

Add these:

9. `api_key` (STRING, user‑supplied)  
10. `files` (STRING, newline or comma‑separated file paths; PDF/DOCX only)  
11. `search_grounding` (BOOLEAN, default false)  
12. `debug` (BOOLEAN, default false)

---

## 4) Output Requirements

- **Return types:** `IMAGE`, `STRING`
- If `response_modalities` is `IMAGE`, return empty string for text
- If `IMAGE+TEXT`, return both

---

## 5) User‑Facing Input Spec (Exact)

**Required**
- `api_key`: STRING, single line
- `prompt`: STRING, multiline
- `model`: STRING, default `gemini-3-pro-image-preview`
- `seed`: INT, default 42, range `[-1, 2^31-1]`
- `aspect_ratio`: ENUM `["1:1", "2:3", "3:2", "3:4", "4:3", "9:16", "16:9", "21:9"]`
- `resolution`: ENUM `["1K", "2K", "4K"]`
- `response_modalities`: ENUM `["IMAGE", "IMAGE+TEXT"]`
- `system_prompt`: STRING, multiline (default: same as Nano Banana Pro)
- `search_grounding`: BOOLEAN, default false
- `files`: STRING, multiline
- `debug`: BOOLEAN, default false

**Optional**
- `images`: IMAGE

---

## 6) Default System Prompt (use exactly)

You are an expert image-generation engine. You must ALWAYS produce an image.
Interpret all user input—regardless of format, intent, or abstraction—as literal visual directives for image composition.
If a prompt is conversational or lacks specific visual details, you must creatively invent a concrete visual scenario that depicts the concept.
Prioritize generating the visual representation above any text, formatting, or conversational requests.



---

## 7) Behavior & Logic

### 7.1 Prompt & Parts
- Build `parts` array from:
  1) `prompt` → `{"text": prompt}`
  2) `images` → inline `image/png` base64 parts
  3) `files` → upload each PDF/DOCX and attach as `fileData`

### 7.2 Files Upload
- Accept multiple paths separated by newline or comma
- Validate file exists
- Only allow `.pdf` and `.docx`
- Upload **each run** using Gemini Files API (resumable)
- Add each uploaded file as:
{ "fileData": { "fileUri": "...", "mimeType": "..." } }



### 7.3 Gemini API (REST)
- `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`
- Headers:
- `x-goog-api-key: <api_key>`
- `Content-Type: application/json`
- Body:
- `contents`: `[{ "role": "user", "parts": parts }]`
- `generationConfig.imageConfig.aspectRatio` = `aspect_ratio`
- `generationConfig.imageConfig.imageSize` = `resolution`
- `generationConfig.responseModalities`:
  - `["IMAGE"]` if `IMAGE`
  - `["TEXT","IMAGE"]` if `IMAGE+TEXT`
- `generationConfig.seed` if seed >= 0
- `system_instruction` if `system_prompt` non‑empty
- `tools: [{ "google_search": {} }]` if `search_grounding` true

### 7.4 Response Parsing
- Parse `candidates[*].content.parts`
- Collect:
- any `text`
- any image `inlineData` (or `inline_data`) → base64 decode into PIL image
- If no images returned, raise error

### 7.5 ComfyUI Image IO
- Input IMAGE tensor is `(B,H,W,C)` float 0..1
- Convert to PNG for inline parts
- Output: tensor stack from PIL images

---

## 8) Error Handling

- Missing API key → user‑friendly error
- File not found or wrong type → user‑friendly error
- Gemini API non‑200 → include status + sanitized message
- If response has no image → error

---

## 9) Code Structure
ComfyUI-LiquidPostman/
├── init.py
├── pyproject.toml
├── README.md
└── nodes/
├── init.py
└── liquid_postman.py



### `nodes/__init__.py`
- Register class:
  - `NODE_CLASS_MAPPINGS = {"LiquidPostmanGeminiImage": LiquidPostmanGeminiImage}`
  - Display name mapping → `Liquid Postman (Gemini Image)`

### Root `__init__.py`
- Export the mappings.

### `pyproject.toml`
[tool.comfy]
PublisherId = "YOUR_PUBLISHER_ID"
Name = "ComfyUI-LiquidPostman"
DisplayName = "Liquid Postman (Gemini Image)"



---

## 10) Dependencies

- `requests`
- `Pillow`

---

## 11) Testing Checklist

- Works with only prompt → returns image
- Works with prompt + images → returns image
- Works with prompt + files → returns image
- Works with `IMAGE+TEXT` → returns image + text
- `search_grounding` true → API request includes `google_search`

---

## 12) Non‑Goals (v1)

- No cost/token display
- No UI file picker (string paths only)
- No streaming

---

## 13) Acceptance Criteria

- Node loads in ComfyUI 0.14.1
- Inputs match official Nano Banana Pro + added fields
- Uses user‑provided API key
- Supports PDF/DOCX files
- Produces IMAGE output
- Optional text output if `IMAGE+TEXT`

---

**Deliverable:** fully working node implementation following this PRD.