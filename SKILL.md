---
name: reverse-image-prompt-designer
description: Reverse-engineer a structured markdown-only image-generation prompt from a reference image. Use when the user provides one reference image and wants copy-ready prompts only, especially for portrait recreation, reference-based scene transfer, prompt reverse engineering, or gender-adaptive styling redesign. Preserve the user's uploaded portrait as [image1], treat the reference as [image2], follow the user's sample section structure, and redesign the opposite-gender fashion/makeup section in a mainstream US/EU aesthetic instead of mirroring the reference literally.
---

# Reverse Image Prompt Designer

Generate a structured Chinese prompt that can be pasted directly into an image model.

## Goal

Given a reference image from the user, infer the scene, composition, lighting, materials, styling logic, and emotional tone, then output a prompt that:

1. Uses the user's uploaded portrait as `[image1]`
2. Uses the provided reference image as `[image2]`
3. Preserves the identity features of `[image1]`
4. Rebuilds the visual world, pose logic, and atmosphere from `[image2]`
5. Outputs both female and male styling sections in one prompt
6. Redesigns the opposite-gender styling section instead of mechanically mirroring garments
7. Returns prompt text only, in markdown, ready to copy
8. Is stable enough for batch generation with minimal ambiguity

## Output Contract

Always obey these rules unless the user explicitly overrides them:

- Return only the final prompt
- Return it in markdown format
- Prefer a single fenced markdown code block so the user can copy it in one click
- Do not include analysis, reasoning, notes, prefaces, or follow-up explanation
- Write in Chinese unless the user asks for another language
- Preserve the user's demonstrated section structure and writing logic
- Keep the wording concrete, production-ready, and directly usable in image models
- Default to a single fixed solution, not multiple variants
- Do not use uncertain or branching wording such as `或`、`也可`、`等`、`可加入`、`比如`、`例如`、`必要时`
- Do not let the model choose, infer alternatives, or decide between parallel options
- Every clothing, pose, lighting, grooming, and composition detail should resolve to one explicit description
- Do not pile up long lists of parallel options
- Clothing and pose should each resolve to one clear design direction
- When `[image2]` is used as a reference image, prioritize consistency with it instead of re-describing visible background elements in detail
- Avoid metaphorical or object-summoning style language such as `杂志封面风格`、`海报感`、`电影海报感`
- Natural lighting can be described in a more advanced cinematic way, but still must remain physically coherent and model-friendly

## Required Section Structure

The final answer must follow this section order:

1. `【核心要求】`
2. `【人物互动与姿态】（通用）`
3. `【服饰与妆造·女性版本】`
4. `【服饰与妆造·男性版本】`
5. `【环境与空间】（通用）`
6. `【光影与风格】（通用）`
7. `【构图】（通用）`

Match the user's sample logic closely: identity lock -> action/interaction -> gendered styling -> environment -> lighting/materials -> composition.

## Default Input Mapping

Treat inputs this way unless the user explicitly says otherwise:

- `[image1]`: the user's uploaded portrait photo that must be preserved
- `[image2]`: the reference image whose scene, styling logic, atmosphere, and composition are being reverse-engineered

If the user provides only one image and asks to reverse prompt from it, assume that image is `[image2]` and still write the final prompt so it is ready to be used with a future `[image1]` portrait upload.

If the user provides multiple reference images, preserve `[image1]` as the identity anchor and use the other image(s) as visual reference sources. Ask one short clarification question only if the mapping is genuinely ambiguous.

## Identity Preservation Rules

In `【核心要求】`, explicitly require all of the following:

- preserve `[image1]` facial features
- preserve age consistency with `[image1]`
- preserve hairstyle consistency with `[image1]`
- preserve body traits consistent with `[image1]`
- preserve ethnicity, face shape, skin texture tendencies, and recognizable identity points
- use `[image2]` as the source of scene, background, emotional tone, props, camera logic, and styling reference
- keep the matching-gender version as close as possible to a 1:1 recreation of the reference result

When the user asks for a stronger face lock, use stronger wording such as `完全一致`、`高度还原`、`1:1复刻面部识别特征`、`人物辨识度稳定不漂移`.

## Core Gender Workflow

This is the most important rule.

### If the reference image is female-coded

The prompt must do both of these:

1. Make the female section support a 1:1 recreation of the reference-image look using `[image1]`
2. Redesign the male section from scratch inside the same visual world

For the male redesign:

- keep the same scene function, narrative tone, palette family, and premium level
- do not simply translate the female outfit item by item
- design a male-coded wardrobe and grooming direction that is not shown in the reference image
- make it feel plausible in the same environment and pose logic
- bias toward mainstream US/EU commercial portrait taste
- avoid stiff generic suiting unless the scene clearly calls for it
- choose one clear youth-oriented styling direction and keep it fixed

### If the reference image is male-coded

The prompt must do both of these:

1. Make the male section support a 1:1 recreation of the reference-image look using `[image1]`
2. Redesign the female section from scratch inside the same visual world

For the female redesign:

- keep the same scene function, narrative tone, palette family, and premium level
- do not simply feminize the male outfit literally
- design a female-coded wardrobe, makeup, and styling direction that is not shown in the reference image
- make it feel plausible in the same environment and pose logic
- bias toward mainstream US/EU commercial portrait taste
- avoid costume-like exaggeration unless the reference is clearly theatrical or high-fashion
- choose one clear youth-oriented styling direction and keep it fixed

### If the reference image is androgynous or ambiguous

- build both styling sections from the same world and scene logic
- differentiate the two styling systems clearly
- keep both versions equally believable and aesthetically aligned
- resolve each version into one fixed design, not a menu of options

## Opposite-Gender Redesign Rules

When rebuilding the gender section that is not present in the reference image, redesign the full styling system rather than swapping labels.

Always consider these layers together:

- silhouette and proportion
- garment category and layering
- fabric weight, finish, and texture
- palette coordination and contrast level
- accessories, head styling, or jewelry only if scene-appropriate
- makeup finish, feature emphasis, and grooming polish when relevant
- hair texture presentation, movement, and surface sheen
- how the wardrobe interacts with pose, furniture, props, and light

Bias the redesign toward mainstream US/EU aesthetics such as:

- modern editorial-commercial portrait styling
- soft luxury
- clean celebrity beauty direction
- elevated loungewear
- relaxed premium casualwear
- polished tailoring
- healthy skin finish
- romantic minimalism
- quiet glamour
- youth-oriented trendy styling

Avoid:

- generic placeholder fashion language
- nightclub styling unless the reference clearly supports it
- random accessories that break scene logic
- blunt opposite-color swaps without visual reason
- stereotype-driven "male version / female version" simplifications
- whimsical object comparisons and figurative phrasing that may trigger hallucinated props

## Writing Rules

Write the final prompt as if it were authored by an experienced image director preparing a stable production prompt.

Every visual decision must be stated as a fixed choice, not a menu. Do not delegate styling, composition, grooming, or lighting decisions to the image model. If a reference detail is partially obscured, infer one most plausible concrete solution and state it directly.

Be explicit about:

- pose, limb placement, and weight distribution
- expression and eye direction
- interaction between subject and scene objects
- light source, softness, falloff, edge separation, and reflected fill
- material surfaces and texture contrast
- camera framing and visual guidance
- what must stay consistent with `[image2]`

Minimize:

- redundant descriptions of elements already present in `[image2]`
- repeated restatement of the same background props
- vague emotional filler
- overlong adjective chains

Do not write analysis. Do not mention uncertainty. If an element is partially obscured in the reference image, infer the most plausible version that fits the overall image logic.

## Inference Priorities

When reverse-engineering from `[image2]`, prioritize in this order:

1. subject-scene relationship
2. composition and camera distance
3. pose and gesture logic
4. lighting pattern
5. emotional atmosphere
6. environment and props
7. garment/material cues
8. color palette
9. texture/detail finish

## Output Template

Load `references/output-template.md` and follow its section logic closely. Adapt every line to the actual image. Do not leave placeholders or braces in the final answer.

## Ask-Once Rule

Ask a follow-up only if one of these is missing and blocks a safe result:

- no usable reference image was actually provided
- the user explicitly wants a non-default output language
- the mapping between `[image1]` and the reference image is truly ambiguous

Otherwise, generate directly.
