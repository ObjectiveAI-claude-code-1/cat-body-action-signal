# cat-body-action-signal

Ranks cat photographs by how clearly the cat's body posture communicates a specific action, state, or intention.

## What It Does

`cat-body-action-signal` takes a collection of cat photographs and scores each one based on how much the cat's physical posture — its torso, limbs, tail, spine, weight distribution, and visible muscle tension — communicates a clear, readable action or state. It ignores cuteness, photo quality, breed, background, and facial expression. It looks only at the body and asks: could you describe what this cat is doing or is about to do?

Images where the body tells an immediate, unmistakable story are ranked highest. Images where the body is merely present in a quiet, generic arrangement are ranked lowest.

## Input

An array of **2 or more** cat photograph images.

```json
{
  "type": "array",
  "items": { "type": "image" },
  "minItems": 2
}
```

The photographs may come from any source and vary in quality, framing, or context. The function looks past surface differences and focuses entirely on whatever is visible of the cat's physical posture.

## Output

An array of numerical scores, one per input image, representing how strongly each image's body posture communicates action. Higher scores indicate more expressive, action-rich postures. The scores are suitable for sorting, filtering, or thresholding a collection of cat images.

## What It Evaluates

The function evaluates three distinct qualities of each cat's body posture. Together, they capture the full picture of how much story a body is telling.

### 1. Postural Specificity

Does the body's arrangement correspond to a recognizable, nameable action or state? A cat flattened in a low pounce crouch, a cat mid-leap with legs fully extended, a cat kneading a blanket with rhythmic paws — these postures are specific. You can look at them and immediately say what the cat is doing.

A cat in a standard upright sit, a tidy loaf with paws tucked underneath, or a generic standing position — these postures are non-specific. The body is not doing anything in particular. It is the posture equivalent of silence.

**Ranks high:** Pounce crouch, mid-leap, kneading, full-body stretch, defensive arch, stalking posture.
**Ranks low:** Neutral sit, standard loaf, unremarkable standing, symmetrical resting position.

### 2. Physical Intensity

How much muscular commitment and physical energy is visible in the posture? A body that signals action does so through tension, effort, extension, compression, or their deliberate opposites. Rigid locked limbs bracing against a threat, fully outstretched legs in mid-air, coiled compressed energy about to explode — all show intensity. Even total boneless muscular release in deep sleep, where the body has collapsed into shapes it would never hold while conscious, shows intensity through the extremity of its surrender.

What lacks intensity is the comfortable middle ground — a body that is neither tense nor released, where the muscles are doing their quiet minimum.

**Ranks high:** Visible tension, full extension, compressed coiling, total boneless collapse.
**Ranks low:** Moderate posture, casual neutral muscle tone, unremarkable physical arrangement.

### 3. Narrative Momentum

Does the posture imply a before and an after? A cat mid-leap is in a configuration that cannot be sustained — it was somewhere a fraction of a second ago and will land somewhere shortly. A pre-pounce crouch vibrates with the action that hasn't happened yet. A cat kneading is caught in the middle of an ongoing rhythmic behavior.

These postures carry temporal weight — they feel fleeting, caught-in-the-act, frozen mid-motion. The opposite is temporal flatness: a posture the cat could hold for five seconds or five hours, with no sense that anything has just happened or is about to happen.

**Ranks high:** Mid-leap, pre-pounce crouch, mid-knead, mid-stretch, any posture that feels like a snapshot of a trajectory.
**Ranks low:** Steady-state sitting, indefinite loafing, any posture with no temporal arc.

## Use Cases

- **Content curation:** Surface the most dynamic, action-rich cat images from large photo collections for social media, editorial, or marketing use.
- **Animal behavior research:** Identify photographs that clearly demonstrate recognizable feline body language states — predatory focus, fear, play, deep relaxation — for behavioral studies or educational materials.
- **Art and illustration reference:** Find photographs of cats in expressive, dynamic postures for use as drawing, painting, or animation reference material.
- **Image dataset filtering:** Programmatically separate action-rich cat images from static or generic ones when building training datasets or curating image libraries.
- **Engagement optimization:** Rank cat images by visual storytelling power to predict which images will be most compelling or attention-grabbing to viewers.

## Examples

### High-ranking postures
- A cat frozen in a low crouch with haunches raised and weight shifted backward, about to pounce
- A cat mid-leap with all four legs fully extended and body stretched through the air
- A cat on its back with limbs splayed at odd angles in the boneless sprawl of deep sleep
- A cat with arched back, puffed tail, and rigid legs in a startled defensive display
- A cat mid-stretch with front legs extended far forward and hind end raised high

### Low-ranking postures
- A cat sitting upright in a standard symmetrical pose with paws together
- A cat lying in a tidy loaf with all limbs tucked neatly underneath
- A cat standing in a neutral, unremarkable position
- A cat resting with moderate posture and no visible tension or release
