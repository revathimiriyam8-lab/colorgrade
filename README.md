# ColorGrade

A video color correction and grading studio with real-time preview and media-processing workflows.

## Overview

ColorGrade provides tools for adjusting video appearance, refining color balance, managing clips, and preparing graded video output.

## Features

- Local video media import.
- Video preview workspace.
- Exposure and contrast controls.
- Saturation and color temperature.
- Highlights and shadows.
- Color wheels.
- Advanced grading controls.
- Color scopes where supported.
- LUT workflows.
- Multi-clip timeline.
- Rendering and export workflow.

## Technology Stack

- React 19
- TypeScript
- Vite
- Tailwind CSS 4
- WebGL
- Node.js and Express
- Multer
- FFmpeg rendering workflow
- Motion
- Lucide React

## Installation

### Prerequisites

- Node.js 20 or later.
- npm.
- FFmpeg for workflows that require local FFmpeg rendering.

```bash
git clone https://github.com/revathimiriyam8-lab/colorgrade.git
cd colorgrade
npm install
npm run dev
```

## Development Commands

```bash
npm run build
npm run preview
npm run lint
```

## Workflow

Import footage, inspect the preview, apply primary corrections, refine the grade, compare the result, configure export settings, and render the output.

## Performance Notes

Video decoding, high-resolution previews, WebGL effects, and rendering depend on available system resources and supported media formats.

## License

See the repository license for usage and distribution terms.
