# ICA Aneurysm Atlas

**MattVoxel** | Interactive Neuroradiology Education

Explore nine internal carotid artery aneurysms on MRA. Designed for medical students, residents and fellows.

Open **Contents** for illustrated lessons and the case index. Use **Explore** to link the ICA model to each MRA. Click a numbered marker to jump to the key slice while keeping the current zoom and pan. Use **Inspect** for a magnified view. **Challenge** lets you practice localization and branch identification.

## Cases and scope

The nine stacks contain central crops of 1,493 deidentified axial images from the author's PACSbin teaching collection. Each stack loads on demand.

The 3D model is schematic. The scoring regions are approximate and intended for self-study. This is an educational tool for teaching anatomy and image interpretation. Do not use it for clinical decisions or formal assessment.

## Running the atlas

Serve the repository root as a static website over HTTPS or on localhost. Keep the `stacks` directory next to `index.html`. Use a current browser with support for DecompressionStream. Opening the web version from a local file path may block image loading.

Practice scores stay in the browser session. Edited targets can be exported as an offline copy and do not change the hosted atlas.
