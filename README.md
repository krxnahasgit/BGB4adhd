✨ Features
🎵 BINAURAL BEATS GENERATOR

Real-time audio synthesis using Web Audio API
Automatic frequency switching based on focus phases
Stereo separation for left/right ear beat generation
No external files needed - everything generated in browser

🧬 SCIENCE-BACKED FOCUS PHASES

Deep Focus (Beta 20Hz) - 40% of session - Analytical thinking
Creative Flow (Alpha 10Hz) - 30% of session - Relaxed awareness
Active Learning (Gamma 35Hz) - 20% of session - Memory formation
Mindful Rest (Theta 6Hz) - 10% of session - Mental recovery

⏱️ SMART TIMER SYSTEM

1-12 hour customizable timer range
Automatic phase transitions based on session progress
Pause/Resume functionality with state preservation
Visual countdown with animated timer circle

🎨 MODERN UI/UX DESIGN

Glassmorphism design with backdrop blur effects
Animated gradient backgrounds that shift colors
Smooth hover animations and micro-interactions
Real-time phase indicators with glowing effects

🎧 AUDIO FEATURES

Web Audio API for high-quality sound generation
Adjustable volume through system controls
Optimized for headphone use (required for binaural beats)
Low CPU usage audio processing

⚙️ CUSTOMIZATION OPTIONS

Custom timer duration input (hours)
Visual feedback for current active phase
Responsive design works on all screen sizes
Single HTML file - no dependencies required

🔄 SESSION MANAGEMENT

Start/Pause/Reset controls
Progress tracking across all phases
Session completion celebration
Status indicators for current activity

🌐 TECHNICAL SPECS

100% offline capable after initial load
Works in all modern browsers
Zero dependencies or frameworks
Lightweight (~15KB single file)
No registration or payment required

🚀 Quick Start
Prerequisites

Any modern web browser (Chrome, Firefox, Safari, Edge)
Headphones or earphones (required for binaural beats)

Installation

Clone the repository:

bash   git clone https://github.com/yourusername/focusflow-timer.git
   cd focusflow-timer

Open the app:

Double-click index.html to open in your browser
OR use Live Server in VS Code for development


Start focusing:

Put on headphones
Set your desired focus time (1-12 hours)
Click "Start Focus Session"
Let the science-backed beats guide your focus!



🔬 Science Behind the App
This timer is based on peer-reviewed research on binaural beats and ADHD/attention enhancement:
Research Citations:

Nigg JT, et al. (2024) - "White and pink noise provide a small but statistically significant benefit on laboratory attention tasks for individuals with ADHD" (Hedges' g=0.249)
Bioulac S, et al. (2022) - "Binaural beats improved subjective studying performance and reduced ADHD symptom severity in university students"
Garcia-Argibay M, et al. (2015) - "Auditory beat stimulation shows promise for enhancing cognitive processes like attention and memory"

How Binaural Beats Work:

Left ear hears base frequency (e.g., 200Hz)
Right ear hears slightly different frequency (e.g., 220Hz)
Brain processes the 20Hz difference as a "beat"
Brainwaves synchronize to this beat frequency (entrainment)
Cognitive state shifts to match the target frequency

🎯 Usage Guide
Basic Usage:

Wear headphones (essential for binaural beats)
Set timer (default: 4 hours, range: 1-12 hours)
Click "Start Focus Session"
Focus on your work while the app handles the rest

Phase Breakdown:

Minutes 0-40%: Deep Focus (Beta waves) - Tackle complex analytical tasks
Minutes 40-70%: Creative Flow (Alpha waves) - Brainstorm and ideate
Minutes 70-90%: Active Learning (Gamma waves) - Study and memorize
Minutes 90-100%: Mindful Rest (Theta waves) - Reflect and recharge

Pro Tips:

Start with shorter sessions (2-3 hours) if you're new to binaural beats
Keep volume low - binaural beats work best at comfortable listening levels
Use during cognitive work - reading, writing, coding, studying
Take breaks between long sessions
Stay hydrated and maintain good posture

🛠️ Technical Details
Built With:

HTML5 - Semantic structure
CSS3 - Modern styling with glassmorphism
Vanilla JavaScript - Zero dependencies
Web Audio API - Real-time audio synthesis

Browser Support:

✅ Chrome 66+
✅ Firefox 60+
✅ Safari 11.1+
✅ Edge 79+

Performance:

Lightweight - Single HTML file (~15KB)
Offline-capable - No internet required after loading
CPU efficient - Optimized audio processing
Memory friendly - Clean resource management

🎨 Customization
Modify Focus Phases:
javascriptthis.phases = [
    { name: 'Deep Focus', freq: 20, duration: 0.4 },     // 40% of session
    { name: 'Creative Flow', freq: 10, duration: 0.3 },   // 30% of session  
    { name: 'Active Learning', freq: 35, duration: 0.2 }, // 20% of session
    { name: 'Mindful Rest', freq: 6, duration: 0.1 }      // 10% of session
];
Change Color Scheme:
css/* Main gradient background */
background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #ff6b6b 100%);

/* Timer circle gradient */
background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
Adjust Audio Settings:
javascript// Volume level (0.0 - 1.0)
this.gainNode.gain.value = 0.1;

// Base frequency for binaural beats
await this.binauralBeats.playBinauralBeats(200, phase.freq);
🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.
Development Setup:

Fork the repository
Create your feature branch (git checkout -b feature/AmazingFeature)
Commit your changes (git commit -m 'Add some AmazingFeature')
Push to the branch (git push origin feature/AmazingFeature)
Open a Pull Request

Ideas for Contributions:

🎵 Additional binaural beat frequencies
📊 Focus session analytics and tracking
🌙 Dark/light mode toggle
📱 Progressive Web App (PWA) features
🎨 Custom themes and color schemes
🔊 White/pink/brown noise options
⏰ Pomodoro technique integration
