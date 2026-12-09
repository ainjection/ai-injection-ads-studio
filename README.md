# AI Injection Ads Studio

Claude Code skills for making ads and sales visuals with AI image and video models: cinematic product ads, UGC-style ads, virtual try-on, remakes of a reference video with your own cast, and a floor-plan service that goes from a 2D plan to a 3D render and a walkthrough video.

## What it makes

| | |
|---|---|
| ![3D floor-plan render](assets/a-render-3d.jpg) | ![Room renders](assets/a-rooms.jpg) |
| A 2D apartment plan turned into a photoreal 3D cutaway (`floorplan-3d-render`). | Room renders made from the same plan, each one matching its room (`floorplan-walkthrough`). |
| ![Aerial walkthrough](assets/a-aerial.jpg) | ![Start and end frame walkthrough](assets/a-startend.jpg) |
| An aerial orbit over the 3D cutaway that descends into the plan (`floorplan-walkthrough`). | A room-to-room move built from a start frame and an end frame (`floorplan-walkthrough`). |
| ![Full tour](assets/a-tour.jpg) | ![Blueprint to built house](assets/a-blueprint-reality.jpg) |
| The full tour in one clip: cutaway, front door, kitchen, bedroom (`floorplan-walkthrough`). | A blueprint that builds itself into a finished house (`floorplan-walkthrough`). |

All plans and properties shown are generated examples, not real listings.

## Who it's for

- Small businesses and freelancers who want product ads and listing visuals without a shoot.
- Agencies offering AI ad creative and want a fixed, repeatable pipeline for each ad type.
- Anyone selling a floor-plan visual service: 3D renders and walkthrough videos from a plan.

Every skill works in phases with a cheap still first and the paid video last, and tells Claude to send you the prompt and the cost and wait for an explicit go before any paid generation.

## Skills

| Skill | What it does | Needs |
|---|---|---|
| `product-ad-cinematic` | A product photo and a brand brief become a cinematic 5 to 10 second ad: four cheap hero-frame options first, then the chosen one is animated. | Higgsfield (paid) |
| `ugc-video-factory` | A person photo, a product photo and a short script become a 9:16 UGC-style ad with the product held or worn naturally. | Higgsfield (paid) |
| `fashion-tryon` | A person photo and a clothing photo become a realistic shot of that person wearing that exact item, optionally animated into a 9:16 fashion clip. | Higgsfield (paid) |
| `copy-video-from-frames` | Remakes a reference video with your own cast: take still frames, change only the people, then animate the frames into long continuous clips. | ffmpeg, yt-dlp; Higgsfield or Google Flow (paid) |
| `floorplan-3d-render` | A floor-plan description or 2D plan becomes a clean approved 2D plan, then a photoreal 3D isometric cutaway. | Higgsfield (paid) |
| `floorplan-walkthrough` | The full floor-plan service: 2D plan, 3D render, then a cinematic walkthrough video (aerial, room by room, or the whole tour in one clip). | Higgsfield Seedance (paid); ffmpeg |

Use people's photos only with their permission, and label realistic AI people as AI where the platform asks for it.

## Install

Copy the skill folders into your Claude Code skills folder, then restart Claude Code.

macOS / Linux:

```sh
git clone <this-repo-url> ai-injection-ads-studio
mkdir -p ~/.claude/skills
cp -r ai-injection-ads-studio/skills/* ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone <this-repo-url> ai-injection-ads-studio
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force .\ai-injection-ads-studio\skills\* "$HOME\.claude\skills\"
```

Then ask for what you want, for example "make a cinematic product ad from this photo", "UGC ad with this product", "floor plan to 3D" or "floorplan walkthrough video".

## Tools used

Several skills here generate images and video through Higgsfield. [Get Higgsfield here](https://higgsfield.ai?fpr=robert-284fc7). New accounts through this link can get a discount.

Affiliate disclosure: this is an affiliate link. We may earn a commission if you sign up, at no extra cost to you.

## Requirements

Tools:
- ffmpeg and ffprobe on your PATH
- yt-dlp, for `copy-video-from-frames` when the reference is a link
- The Higgsfield MCP connector in Claude Code

Paid services:
- Higgsfield credits for every image and video generation in this repo (Nano Banana Pro, GPT Image 2, Seedance, Kling and similar)
- Google Flow (paid credits) as an alternative video route for `copy-video-from-frames`

## Credits

- `product-ad-cinematic`, `ugc-video-factory`, `fashion-tryon`, `floorplan-3d-render` and `floorplan-walkthrough` are adapted from recipes in [SamurAIGPT/Generative-Media-Skills](https://github.com/SamurAIGPT/Generative-Media-Skills) (MIT) and rebuilt to run on Higgsfield. The licence is kept in each skill folder as `LICENSE-Generative-Media-Skills-MIT.txt`.

## Licence

MIT, see [LICENSE](LICENSE). Third-party files keep their own licences as listed above.

---

Built by AI Injection. If you want to see how these skills are used on real jobs, and pick up new ones as they are built, join the AI Injection community on Skool: https://www.skool.com/ai-injection-4241
