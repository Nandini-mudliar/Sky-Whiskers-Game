<div align="center">

  <h1>✈️ Sky Whiskers</h1>
  <p>
    <strong>Endless 3D Open-World Biplane Adventure</strong><br />
    Soar across 5 seamless procedural biomes alongside 4 AI creature pilots in a single-file WebGL experience.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Three.js-r128-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js r128" />
    <img src="https://img.shields.io/badge/WebGL-Shaders-FF6B6B?style=for-the-badge&logo=webgl&logoColor=white" alt="WebGL Shaders" />
    <img src="https://img.shields.io/badge/Web_Audio-Synthesized-4ECDC4?style=for-the-badge" alt="Web Audio" />
    <img src="https://img.shields.io/badge/Build-Single_HTML_File-3B82F6?style=for-the-badge&logo=html5&logoColor=white" alt="Single HTML File" />
  </p>
<p align="center">
  <img
    src="https://raw.githubusercontent.com/Nandini-mudliar/Sky-Whiskers-Game/refs/heads/main/Screenshot%202026-12-10%20103607.png"
    alt="img"
    width="100%"
  />
</p>

  <p>
    <a href="#-features">Features</a> •
    <a href="#-biomes">Biomes</a> •
    <a href="#-squadron">Squadron</a> •
    <a href="#-controls">Controls</a> •
    <a href="#-quick-start">Quick Start</a>
  </p>

</div>

<hr />

<h2>✨ Features</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🌍 Endless Procedural World</h3>
      <p>Seamless <code>5×5</code> chunk streaming (<code>160×160</code> units per chunk) powered by deterministic 2D fractal Brownian motion (fBm) noise, terraced hillsides, and winding river valleys.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🎨 Custom GLSL &amp; PBR Visuals</h3>
      <p>Reflective Fresnel water shader with sun glints, animated cliff waterfalls with mist and rainbows, atmospheric Mie sky dome, and procedural canvas-generated PBR textures.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🐾 5 Playable Creature Pilots</h3>
      <p>Fly with 4 AI wingmates circling the open world in real time. Click any pilot chip in the HUD to swap planes and characters mid-flight.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🎵 Zero-Asset Web Audio</h3>
      <p>Built-in procedural synthesizer generates a Japanese pentatonic flute melody, dynamic propeller hum, water-skim splashes, and ring-boost chimes.</p>
    </td>
  </tr>
</table>

<hr />

<h2>🗺️ Biomes</h2>

<table>
  <thead>
    <tr>
      <th align="left">Biome</th>
      <th align="left">Environment &amp; Landmarks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>🌸 Sakura Valley</strong></td>
      <td>Cherry blossom canopies, terraced hillsides, water Torii gates, waterfalls with rainbows, castles, and <em>koinobori</em> villages</td>
    </tr>
    <tr>
      <td><strong>🏔️ Alpine Peaks</strong></td>
      <td>Snow-capped jagged ridges and evergreen pine forests</td>
    </tr>
    <tr>
      <td><strong>🏝️ Sunlit Lagoon</strong></td>
      <td>Sandy coves, palm trees, and reflective turquoise water</td>
    </tr>
    <tr>
      <td><strong>🍁 Autumn Highlands</strong></td>
      <td>Crimson and amber foliage across rolling hills</td>
    </tr>
    <tr>
      <td><strong>🏜️ Golden Canyon</strong></td>
      <td>Terraced desert mesas and warm canyon cliffs</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>🐾 Squadron</h2>

<div align="center">
  <table>
    <tr>
      <td align="center"><strong>🐱 Mochi</strong><br /><sub>Calico Cat • Red Biplane</sub></td>
      <td align="center"><strong>🦊 Kitsu</strong><br /><sub>Shiba Fox • Teal Biplane</sub></td>
      <td align="center"><strong>🐼 Boba</strong><br /><sub>Red Panda • Amber Biplane</sub></td>
      <td align="center"><strong>🐰 Pip</strong><br /><sub>Sky Bunny • Blue Biplane</sub></td>
      <td align="center"><strong>🐻 Taro</strong><br /><sub>Bear Cub • Violet Biplane</sub></td>
    </tr>
  </table>
</div>

<hr />

<h2>🎮 Controls</h2>

<table>
  <thead>
    <tr>
      <th align="left">Action</th>
      <th align="center">Keyboard</th>
      <th align="center">Touch / On-Screen HUD</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Speed Up (Front)</strong></td>
      <td align="center"><kbd>W</kbd> or <kbd>↑</kbd></td>
      <td align="center"><code>▲ FRONT</code></td>
    </tr>
    <tr>
      <td><strong>Slow Down (Back)</strong></td>
      <td align="center"><kbd>S</kbd> or <kbd>↓</kbd></td>
      <td align="center"><code>▼ BACK</code></td>
    </tr>
    <tr>
      <td><strong>Bank Left / Right</strong></td>
      <td align="center"><kbd>A</kbd> / <kbd>D</kbd> or <kbd>←</kbd> / <kbd>→</kbd></td>
      <td align="center"><code>◀ LEFT</code> / <code>▶ RIGHT</code></td>
    </tr>
    <tr>
      <td><strong>Climb / Dive</strong></td>
      <td align="center"><kbd>Space</kbd> / <kbd>Q</kbd></td>
      <td align="center"><code>↑ CLIMB</code> / <code>↓ DIVE</code></td>
    </tr>
    <tr>
      <td><strong>Turbo Boost</strong></td>
      <td align="center"><kbd>Shift</kbd></td>
      <td align="center"><code>⚡ TURBO BOOST</code></td>
    </tr>
    <tr>
      <td><strong>Camera &amp; Audio</strong></td>
      <td align="center">—</td>
      <td align="center"><code>Cam</code> &amp; <code>Sound</code> toolbar buttons</td>
    </tr>
  </tbody>
</table>

<hr />

<h2>🚀 Quick Start</h2>

<ol>
  <li>Download or clone the repository.</li>
  <li>Open <code>index.html</code> in any modern desktop or mobile browser (requires internet access to load <code>Three.js r128</code> from CDNJS).</li>
  <li>Click <strong>Take Off!</strong> to launch and start synthesized audio.</li>
</ol>

<details>
  <summary><strong>🛠️ Tech Stack &amp; Architecture</strong></summary>
  <br />
  <ul>
    <li><strong>3D Engine:</strong> Three.js (<code>r128</code>) with ACES Filmic tone mapping and soft shadow maps</li>
    <li><strong>Shaders:</strong> Custom GLSL sky dome, reflective water, and animated waterfall shaders</li>
    <li><strong>Terrain &amp; Foliage:</strong> Procedural fBm heightfield + <code>InstancedMesh</code> forest batching</li>
    <li><strong>Audio:</strong> Native Web Audio API oscillators and low-pass filters</li>
  </ul>
</details>
