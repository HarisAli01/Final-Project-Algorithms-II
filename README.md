# Algorithm Visualization Tool

An interactive, educational platform for visualizing classic algorithms. Step through execution in real-time, adjust animation speed, and explore complexity analysis with hands-on examples.

## 📊 Algorithms Included

### 1. **FFT (Fast Fourier Transform)**
- Visualize butterfly networks and recursive decomposition
- Display roots of unity on the complex plane
- Compare O(n log n) FFT vs O(n²) naive polynomial multiplication
- Trace the evaluate-multiply-interpolate pipeline

### 2. **RSA Cryptography**
- Step through key generation with custom prime numbers
- Visualize the Extended Euclidean Algorithm
- Trace square-and-multiply modular exponentiation
- Encrypt/decrypt messages step-by-step

### 3. **Closest Pair of Points**
- Visualize divide-and-conquer recursion on 2D point sets
- Highlight active candidate pairs during the search
- Display strip boundaries and comparison traces
- Show O(n log n) complexity in action

### 4. **Vertex Cover Problem**
- Interactive NP-hard problem solver
- Visual selection and validation of vertex covers
- Graph manipulation and constraint checking

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No server installation required

### Running Locally

**Option 1: Direct File Access**
1. Download or clone the repository
2. Open `index.html` in your browser

**Option 2: Live Server (Recommended)**
```bash
# If using VS Code with Live Server extension
# Right-click index.html → Open with Live Server
```

Or use any local HTTP server:
```bash
python -m http.server 8000
# Then open http://localhost:8000
```

## 📖 How to Use

Each visualization follows the same workflow:

1. **Enter Input** – Use presets or custom values in the left control panel
2. **Build Steps** – Click "Build Steps" to prepare the animation
3. **Play/Step** – Use Play (▶) for auto-animation or Step (↪) for line-by-line control
4. **Adjust Speed** – Slider controls playback speed (0.25x – 4x)
5. **Follow Code** – Highlighted pseudocode and live explanation sync with animation
6. **Jump History** – Click any row in the History table to jump directly to that step

## 🎨 Features

- **Real-time Animation** – 250ms smooth transitions with SVG rendering
- **Complexity Analysis** – Displays O() bounds for each algorithm
- **Interactive History** – Click-to-jump step navigation
- **Responsive Layout** – Fixed 420px control sidebar + expandable visualization area
- **Dark Theme** – GitHub-inspired dark color scheme
- **Mobile-Friendly** – Adapts to various screen sizes

## 📁 Project Structure

```
.
├── index.html           # Main navigation hub
├── fft.html            # Fast Fourier Transform visualization
├── rsa.html            # RSA cryptography visualization
├── closest_pair.html   # Closest pair algorithm visualization
├── vertex_cover.html   # Vertex cover problem visualization
└── README.md           # This file
```

## 🛠️ Technology Stack

- **Frontend**: Vanilla JavaScript, HTML5, CSS3
- **Visualization**: SVG with CSS transitions
- **Layout**: CSS Grid (420px sidebar + 1fr main content)
- **Architecture**: Immutable state machine with step-based replay

## 🎓 Educational Purpose

This tool is designed for:
- Computer Science students learning algorithm fundamentals
- Educators demonstrating complex concepts visually
- Interview candidates reviewing classic algorithms
- Anyone curious about how algorithms work under the hood

## 🔧 Code Architecture

Each HTML file contains:
- **DOM Setup** – Structured sidebar (controls, inputs, history) and main visualization area
- **State Machine** – Immutable steps representing algorithm execution
- **SVG Renderer** – Converts state to visual elements with smooth transitions
- **Event Handlers** – Play/pause/step controls and input validation

Key patterns:
```javascript
// Step-based state
state.steps = [
  { action: "...", lineNo: 1, values: {...} },
  { action: "...", lineNo: 2, values: {...} },
  ...
];

// Render current step
function renderStep(stepIndex) {
  const step = state.steps[stepIndex];
  // Update SVG, history, pseudocode, explanation
}
```

## 📝 License

Educational use – see repository for licensing details.

## 🤝 Contributing

To add a new algorithm or improve visualizations:
1. Follow the existing HTML structure (aside + main grid layout)
2. Implement state machine for step generation
3. Add SVG rendering logic for visualization
4. Update `index.html` with a link to your new visualization

## 📧 Questions?

For issues, suggestions, or improvements, open a GitHub issue or contact the maintainer.

---

**Last Updated**: April 2026  
**Status**: Active Development
