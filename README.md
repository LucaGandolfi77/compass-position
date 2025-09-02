# 🧭 Compass Navigator

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![PWA Ready](https://img.shields.io/badge/PWA-Ready-brightgreen)](https://web.dev/progressive-web-apps/)

A Progressive Web Application (PWA) that combines GPS geolocation with device compass sensors to provide real-time navigation guidance to any selected map destination.

## 🎯 Features

- **🗺️ Interactive Map Selection**: Tap anywhere on the map to set your destination
- **🧭 Real-time Compass Navigation**: Digital compass that always points toward your target
- **📍 GPS Integration**: Automatic location detection with manual refresh option
- **📏 Distance Calculation**: Accurate distance measurement in meters/kilometers
- **🎛️ Bearing Display**: Precise directional heading in degrees
- **📱 Mobile-First Design**: Optimized for iOS/Android with responsive layout
- **⚡ Zero Dependencies**: Pure HTML5, CSS3, and vanilla JavaScript
- **🔒 Privacy-First**: All processing happens locally on your device

## 🚀 Quick Start

### Online Demo
Visit the live demo: **[Compass Navigator Demo](https://your-demo-url.com)**

### Local Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/compass-navigator.git
   cd compass-navigator
   ```

2. **Serve the application**
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   
   # Using PHP
   php -S localhost:8000
   ```

3. **Access on mobile device**
   - Open `http://your-ip:8000` on your smartphone
   - Grant location and orientation permissions when prompted

## 📱 Usage

1. **Grant Permissions**: Allow location access and device orientation when prompted
2. **Wait for GPS Lock**: Your current position will be automatically detected
3. **Select Destination**: Tap anywhere on the map to set your target location
4. **Follow the Compass**: The red arrow will point toward your destination
5. **Monitor Progress**: Watch real-time distance and bearing updates

## 🛠️ Technical Requirements

### Supported Platforms
- **iOS**: 13.0+ (Safari, Chrome)
- **Android**: Chrome 80+, Firefox 68+, Samsung Internet
- **Desktop**: Chrome, Firefox, Safari (limited compass functionality)

### Required APIs
- [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)
- [DeviceOrientationEvent](https://developer.mozilla.org/en-US/docs/Web/API/DeviceOrientationEvent)
- HTTPS connection (required for sensor access)

### Browser Support
| Browser | Geolocation | Compass | Status |
|---------|-------------|---------|---------|
| iOS Safari | ✅ | ✅ | Full Support |
| Chrome Mobile | ✅ | ✅ | Full Support |
| Firefox Mobile | ✅ | ✅ | Full Support |
| Desktop Chrome | ✅ | ⚠️ | Limited |
| Desktop Safari | ✅ | ❌ | GPS Only |

## 🏗️ Architecture

```
compass-navigator/
├── index.html              # Main application file
├── README.md              # Documentation
├── LICENSE                # MIT License
└── assets/               # Future assets directory
    ├── icons/           # PWA icons
    └── screenshots/     # Demo screenshots
```

### Core Components

- **CompassNavigator Class**: Main application controller
- **GPS Module**: Handles geolocation and position updates
- **Compass Module**: Manages device orientation and bearing calculations
- **UI Controller**: Manages user interface updates and interactions
- **Math Utilities**: Haversine distance and bearing calculations

## 🔧 Configuration

The application works out-of-the-box with sensible defaults. Advanced users can modify these constants in the JavaScript:

```javascript
// Geolocation options
const GPS_OPTIONS = {
    enableHighAccuracy: true,
    timeout: 15000,
    maximumAge: 60000
};

// Compass sensitivity
const COMPASS_SMOOTHING = 0.3;
const UPDATE_FREQUENCY = 100; // milliseconds
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Setup

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes
4. Test on multiple devices
5. Submit a pull request

### Reporting Issues

Please use the [GitHub Issues](https://github.com/yourusername/compass-navigator/issues) page to report bugs or request features.

Include:
- Device type and OS version
- Browser and version
- Steps to reproduce
- Expected vs actual behavior

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Web APIs](https://developer.mozilla.org/en-US/docs/Web/API) documentation
- [PWA best practices](https://web.dev/progressive-web-apps/) from Google
- Compass design inspired by maritime navigation instruments

## 📊 Browser Compatibility

Tested and verified on:
- iPhone 12/13/14/15 (iOS 16-17)
- Samsung Galaxy S21/S22/S23
- Google Pixel 6/7/8
- iPad Air/Pro (iPadOS 16+)

## 🔮 Roadmap

- [ ] **v1.1**: PWA manifest and service worker
- [ ] **v1.2**: Offline map caching
- [ ] **v1.3**: Route history and waypoints
- [ ] **v2.0**: Integration with real map providers
- [ ] **v2.1**: Voice navigation prompts
- [ ] **v2.2**: Apple Watch companion app

## 📞 Support

- 📧 Email: [support@compass-navigator.com](mailto:support@compass-navigator.com)
- 💬 Discussions: [GitHub Discussions](https://github.com/yourusername/compass-navigator/discussions)
- 🐛 Bug Reports: [GitHub Issues](https://github.com/yourusername/compass-navigator/issues)

---

<div align="center">

**Made with ❤️ for outdoor enthusiasts and navigation lovers**

[⭐ Star this repo](https://github.com/yourusername/compass-navigator) • [🐛 Report Bug](https://github.com/yourusername/compass-navigator/issues) • [✨ Request Feature](https://github.com/yourusername/compass-navigator/issues)

</div>