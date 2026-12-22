# 两个 AI 角色资源包

两个虚构成年女性角色的完整参考资源，可作为 AI 图片 / 视频生成的角色与脸部一致性参考。

## 角色 1：白裙黑长直
- ID：`char_20261221_whitedress`
- 调出短语：「调白裙黑长直」「黑长直角色」
- 锁定：黑长直发、白色毛绒发夹（侧别以锚点图为准）、白色细吊带高低摆雪纺裙、白色细带高跟凉鞋
- 主参考：`character-lab/images/img_20261221_anchor.webp`
- 角色卡：`character-lab/images/img_20261221_whitedress_card_lineup.webp`

## 角色 2：浅金短卷发白裙
- ID：`char_20261221_blondebob`
- 调出短语：「调浅金短卷发」「金发短发角色」
- 锁定：浅金短波波卷发（侧分、无刘海）、左眼下小痣、珍珠耳钉、白色罗纹细肩带连衣短裙、白色尖头细高跟鞋；痣和耳钉不换边、不镜像
- 面部参考：`character-lab/images/img_20261221_blonde_face.png`
- 角色卡：`character-lab/images/img_20261221_blonde_card_studio.webp`

## 包内结构
- `character-lab/library.json`：2 个角色、2 条 renders，含形象锁定与角色卡提示词
- `character-lab/images/`：锚点图、角色卡、三视图、表情图、渲染图
- `character-lab/library/{hair,outfit,shoe,pose}/`：发型 / 服装 / 鞋 / 姿势素材，每类 2 条

## 使用说明
生成时以角色卡或锚点图为身份参考，保持同一张脸、发型与服装；两个名字均为暂用名，年龄、身高等未设定字段保持空白，不要编造。不得用于冒充真实人物。

## 许可（禁止商业使用）

本仓库的角色档案、图片与全部素材采用 **CC BY-NC 4.0**（Creative Commons Attribution-NonCommercial 4.0 International）许可：

- ✅ 可以：非商业目的下分享、复制、改作（包括用于 AI 图片 / 视频生成的角色参考）
- ✅ 必须：署名 `yitongwang614-lang`，附许可链接，注明是否改动
- ❌ **禁止商业使用**：不得出售本素材或其衍生作品，不得用于付费产品/服务、广告或任何以商业利益或金钱补偿为主要目的的用途；商用需另行取得版权方书面许可

许可全文见 [LICENSE](LICENSE) 与 https://creativecommons.org/licenses/by-nc/4.0/legalcode
