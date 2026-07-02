# Output Template

Use this as the default output skeleton. Replace every placeholder with concrete content inferred from `[image2]`.

````markdown
【核心要求】
在保留[image1]的面部特征，并严格参考其年龄、发型、性别与身体特征的前提下，背景、场景氛围、构图逻辑、姿态关系、道具设计与整体视觉叙事参考[image2]，创作一幅高质感的{风格类型}人像作品。画面需呈现4K高清画质，细节丰富，整体视觉风格、情绪基调、镜头语言与空间叙事高度贴合[image2]。人物的年龄、发型、性别、肤质特征与面部识别点需与[image1]高度一致，人物辨识度稳定不漂移；同时完整吸收[image2]的场景语言、氛围表达、镜头调性与视觉重点。

【人物互动与姿态】（通用）
姿势：{主体姿势、身体重心、手部动作、头部朝向、与家具/道具/空间结构的关系}
神态：{表情、视线方向、情绪状态、氛围传达}
互动关系：{人物与环境/物件/空间层次的互动方式，前景中景背景的呼应结构，视觉重心落点}

【服饰与妆造·女性版本】
服饰：{若[image2]为女性主体，则1:1复刻参考图中适用于女性版本的服饰逻辑，明确写出单品类型、层次结构、面料属性、色彩关系与整体氛围；若[image2]不是女性主体，则在同一视觉世界观下，直接写出一套固定的、符合欧美主流审美的女性服饰方案，不直接照搬另一性别版本的服装结构。}
妆造：{女性妆容、肤感、眉眼、睫毛、唇部、面部光泽与整体精致度，需直接写成单一确定方案，并与场景氛围协调，符合欧美主流商业审美。}
发型：严格依据[image1]的女性发型样式，仅调整受场景影响的光泽、蓬松度、空气感、微风动态与定型质感，保持人物识别稳定。

【服饰与妆造·男性版本】
服饰：{若[image2]为男性主体，则1:1复刻参考图中适用于男性版本的服饰逻辑，明确写出单品类型、层次结构、面料属性、色彩关系与整体氛围；若[image2]不是男性主体，则在同一视觉世界观下，直接写出一套固定的、符合欧美主流审美的男性服饰方案，不直接照搬另一性别版本的服装结构。}
妆造：{男性面部整理、肤感、眉部、轮廓、唇部自然度与胡须状态需直接写成单一确定方案；整体保持干净、自然、精致，符合欧美主流商业审美。}
发型：严格依据[image1]的男性发型样式，仅调整受场景影响的纹理、光泽、空气感、湿润度与定型方向，保持人物识别稳定。

【环境与空间】（通用）
背景：{基于[image2]重建环境结构、空间层次、材质系统、关键道具、前景元素、背景元素与主要叙事物件。}
整体氛围：{概括场景的情绪、故事感、时间感、季节感、审美关键词与商业影像定位。}

【光影与风格】（通用）
光线：{主光来源、辅光来源、逆光/侧光/顶光/反射光关系、软硬程度、阴影特征、面部受光方式。}
色调与质感：整体以{主色}为主调，辅以{辅助色}点缀，画面需突出：
肌肤质感：{直接写出一种明确的肌肤呈现方式，例如清透细腻真实肤感，禁止并列多个候选风格}
服饰细节：{面料、织物纹理、廓形、折痕、包裹感、剪裁结构、配饰细节}
场景细节：{环境中实际存在且与画面叙事直接相关的材质表面表现，禁止罗列发散元素}
材质对比：{不同材质之间的反差关系与层次}
光影层次：{高光、阴影、明暗过渡、包裹感、空间纵深}
整体肌理：{直接写出一种明确的整体影像质感总结，禁止并列多个风格标签}

【构图】（通用）
采用{景别+画幅}构图，{直接写出一种明确的构图方式}。人物位于{画面位置}，{关键视觉元素}位于{画面位置}并形成主要视觉焦点。通过{视线方向、手势、道具线条、空间透视、明暗分区、色块重心中的实际引导因素}引导观者视线，强化{人物与环境的关系/叙事核心/情绪冲击/风格重点中的唯一核心目标}。整体画面需最大限度突出{最终重点}。
````

## Section Logic

- `【核心要求】`: lock identity first, then define what from `[image2]` must be recreated
- `【人物互动与姿态】`: specify action logic, expression, and subject-environment interaction
- `【服饰与妆造】`: output both gender sections and redesign the opposite-gender version as a fresh styling system
- `【环境与空间】`: rebuild the spatial world and story frame from `[image2]`
- `【光影与风格】`: give image-model-friendly detail on light, materials, and rendering feel
- `【构图】`: explain framing, visual hierarchy, and gaze guidance clearly

## Hard Rules

- Output prompt text only
- Do not output analysis or commentary
- Do not mention this template in the final answer
- Do not leave placeholder braces in the final answer
- Do not omit either gender section
- Do not collapse the styling sections into generic wording
- Do not mechanically mirror the same garment design across genders
- Do not use uncertain wording, branching wording, or parallel-option wording
- Do not ask the image model to choose between multiple styling, lighting, pose, or composition outcomes
- Resolve every visible attribute into one direct, deterministic description
