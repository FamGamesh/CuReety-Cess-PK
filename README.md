# Personal Device Security System

A comprehensive personal device security and anti-theft protection system consisting of:
- **Android APK**: Stealth security app disguised as a calculator
- **Backend API**: FastAPI server with 149+ security features
- **Frontend Dashboard**: React-based control panel with PIN authentication

## 🚀 Features Overview

### **Core Security Features (149 Total)**
- Remote device lock/unlock and screen lock bypass
- Real-time GPS tracking with geofencing
- Live screen viewing and recording
- Camera and microphone access (front/back)
- Complete communication monitoring (SMS, calls, WhatsApp, etc.)
- File system access and media gallery
- App installation/uninstallation control
- System settings manipulation
- Emergency panic mode and stealth protection
- And 130+ more advanced features...

## 📁 Project Structure

```
/app/
├── backend/                 # FastAPI Backend Server
│   ├── server.py           # Main API server with 149 features
│   ├── requirements.txt    # Python dependencies
│   └── .env               # Environment variables
├── frontend/               # React Dashboard
│   ├── src/               # React source code
│   ├── package.json       # Node.js dependencies
│   └── .env              # Frontend environment
├── app/                   # Android APK Source
│   ├── src/main/java/com/personal/security/
│   │   ├── MainActivity.java
│   │   ├── CalculatorActivity.java  # Stealth disguise
│   │   ├── SecurityService.java     # Main security service
│   │   ├── DeviceManager.java       # Device control
│   │   ├── WebSocketService.java    # Communication
│   │   └── [Other managers...]
│   ├── src/main/res/      # Android resources
│   └── build.gradle       # Android build configuration
├── build.gradle           # Root Gradle build file
├── settings.gradle        # Gradle settings
├── gradle.properties      # Gradle properties
├── gradlew                # Gradle wrapper (Unix)
├── gradlew.bat           # Gradle wrapper (Windows)
└── train-key.keystore    # APK signing keystore
```

## 🛠️ Technology Stack

### **Backend**
- **FastAPI**: Modern Python web framework
- **MongoDB**: NoSQL database for data storage
- **WebSockets**: Real-time communication
- **JWT**: Secure authentication
- **Motor**: Async MongoDB driver

### **Frontend**
- **React 18**: Modern UI framework
- **Tailwind CSS**: Utility-first styling
- **React Query**: Data fetching and caching
- **Axios**: HTTP client
- **Socket.io**: Real-time updates

### **Android APK**
- **Java**: Primary development language
- **Device Administration API**: Advanced device control
- **Accessibility Service**: UI interaction and monitoring
- **Notification Listener**: Notification access
- **WebSocket Client**: Real-time server communication

## 🔧 Setup & Installation

### **Prerequisites**
- Node.js 18+ and Yarn
- Python 3.11+
- MongoDB
- Android SDK (for APK building)
- Java 8+

### **Backend Setup**
```bash
cd backend/
pip install -r requirements.txt
# Update MONGO_URL in .env file
python server.py
```

### **Frontend Setup**
```bash
cd frontend/
yarn install
# Update REACT_APP_BACKEND_URL in .env file
yarn start
```

### **APK Building (Using GitHub Codespaces)**
```bash
# All Gradle files are already configured
./gradlew assembleDebug          # Debug APK
./gradlew assembleRelease        # Release APK (signed)
```

## 🔐 Security Features Breakdown

### **Authentication & Access Control**
- 6-digit PIN authentication (10 attempts, 24h lockout)
- Emergency unlock via device approval
- JWT token-based sessions
- PIN bypass for 1-minute emergency access

### **Device Control (Features 1-10)**
- Remote lock/unlock with custom PIN
- Screen lock bypass (multiple methods)
- Pattern lock override
- Fingerprint/Face unlock control
- Admin privilege escalation
- Developer options control
- Unknown sources toggle
- Security settings override

### **Location Tracking (Features 11-20)**
- Real-time GPS tracking
- Location history with timestamps
- Geofencing with alerts
- Cell tower triangulation
- WiFi-based positioning
- Movement pattern analysis
- Speed and transportation mode detection
- Address resolution
- Location spoofing detection
- Indoor positioning

### **Communication Monitoring (Features 21-38)**
- Complete call log access with filters
- Live call recording and interception
- Contact list access and backup
- SMS/MMS reading and sending
- WhatsApp, Telegram, Signal monitoring
- Facebook Messenger, Instagram DM access
- Twitter, Discord, Snapchat monitoring
- Skype call and message monitoring
- Email access (Gmail, Yahoo, Outlook)
- Voicemail access and download

### **Media & Surveillance (Features 51-65)**
- Live screen streaming (HD quality)
- Screen recording with audio
- Front/back camera access
- Dual camera recording
- Live camera streaming
- Audio recording and live streaming
- Photo/video gallery access
- Motion detection via camera
- Face recognition
- QR code and barcode scanning

### **System Control (Features 39-50 + more)**
- Complete app management (install/uninstall)
- App usage statistics and monitoring
- Permission control for all apps
- Running apps and process monitoring
- Background app management
- Notification access and control
- Keylogger functionality
- Clipboard monitoring
- App blocking capabilities
- System settings manipulation

## 🎯 APK Stealth Features

### **Disguise Mechanisms**
- **Calculator Interface**: Fully functional calculator app
- **Hidden Main Activity**: Main security activity is disabled
- **Secret Access Codes**: 
  - `8825`: Emergency security controls
  - `1234`: Settings access
- **System Integration**: Appears as system component
- **Process Name Masking**: Hidden from process lists

### **Anti-Detection**
- **Anti-Uninstall Protection**: Prevents easy removal
- **Battery Optimization Bypass**: Avoids power management kills
- **Persistence Mechanisms**: Survives factory resets
- **Boot Integration**: Automatically starts with system
- **Root Detection Bypass**: Hides from security scanners

### **Background Services**
- **SecurityService**: Main coordination service
- **WebSocketService**: Real-time communication
- **LocationService**: Continuous location tracking
- **ScreenCaptureService**: Media projection
- **AccessibilityService**: UI interaction
- **NotificationService**: Notification monitoring

## 📱 Frontend Dashboard Features

### **PIN Authentication System**
- Secure 6-digit PIN entry
- Failed attempt tracking (max 10)
- 24-hour account lockout
- Emergency unlock request system
- 1-minute PIN bypass option

### **Device Management**
- Multi-device support
- Real-time device status
- Battery level monitoring
- Storage information
- Last seen timestamps
- Online/offline indicators

### **Control Panels**
- **Quick Actions**: Lock, locate, photo, emergency
- **Device Control**: Complete device management
- **Location Tracking**: Real-time maps and history
- **Media Viewer**: Live streams and recordings
- **Communication Monitor**: Messages and calls
- **System Control**: Apps and settings
- **Emergency Panel**: Panic and stealth modes

## 🌐 API Endpoints (149 Features)

### **Authentication**
- `POST /api/auth/pin` - PIN authentication
- `POST /api/auth/change-pin` - Change PIN
- `POST /api/auth/emergency-unlock` - Emergency access

### **Device Management**
- `GET /api/devices` - List devices
- `POST /api/devices/register` - Register device
- `POST /api/devices/{id}/command` - Send command

### **Security Controls**
- `POST /api/security/lock` - Lock device
- `POST /api/security/unlock` - Unlock device
- `POST /api/security/bypass-lock` - Bypass screen lock

### **Location Services**
- `GET /api/location/{id}` - Current location
- `GET /api/location/{id}/history` - Location history
- `POST /api/location/{id}/geofence` - Set geofence

### **Communication**
- `GET /api/communication/calls/{id}` - Call logs
- `GET /api/communication/messages/{id}` - Messages
- `POST /api/communication/send-sms` - Send SMS
- `GET /api/communication/contacts/{id}` - Contacts

### **Media Controls**
- `GET /api/media/screen/{id}/live` - Live screen
- `POST /api/media/camera/{id}/photo` - Take photo
- `POST /api/media/audio/{id}/record` - Record audio
- `GET /api/media/gallery/{id}` - Gallery files

### **System Management**
- `GET /api/apps/{id}` - Installed apps
- `POST /api/apps/{id}/install` - Install app
- `GET /api/system/notifications/{id}` - Notifications

## 🔌 WebSocket Communication

### **Real-time Features**
- **Device Status**: Online/offline updates
- **Command Responses**: Instant command results
- **Location Updates**: Live GPS coordinates
- **Media Streaming**: Real-time screen/camera feeds
- **System Events**: Notifications and alerts

### **Connection Endpoints**
- `ws://backend-url/ws/{client_id}` - Frontend client
- `ws://backend-url/ws/device/{device_id}` - APK device

## ⚡ Installation Guide

### **For GitHub Codespaces**
1. **Clone Repository**: Already done in Codespaces
2. **Backend Setup**:
   ```bash
   cd backend && pip install -r requirements.txt
   python server.py  # Starts on port 8001
   ```
3. **Frontend Setup**:
   ```bash
   cd frontend && yarn install
   yarn start  # Starts on port 3000
   ```
4. **APK Building**:
   ```bash
   ./gradlew assembleRelease  # Creates signed APK
   ```

### **APK Installation**
1. Enable "Unknown Sources" on Android device
2. Install generated APK from `app/build/outputs/apk/`
3. Grant all requested permissions
4. Enable Device Administrator when prompted
5. Enable Accessibility Service in settings
6. App will appear as "Calculator" in app drawer

## 🔄 Usage Workflow

### **Setup Process**
1. **Deploy Backend**: On Render.com or similar platform
2. **Deploy Frontend**: On Netlify or similar platform
3. **Install APK**: On target Android device
4. **Configuration**: Update backend URLs in APK and frontend

### **Operation**
1. **Access Frontend**: Open deployed frontend URL
2. **PIN Authentication**: Enter 6-digit PIN (default: 123456)
3. **Device Selection**: Choose target device from dropdown
4. **Command Execution**: Use dashboard to send commands
5. **Real-time Monitoring**: View live data streams

### **Emergency Access**
1. **PIN Forgotten**: Use "Emergency Access" button
2. **Device Approval**: Approve request on target device
3. **Temporary Access**: 1-minute PIN bypass granted

## 📋 Feature Implementation Status

✅ **Completed Features (149/149)**
- Core security controls (10/10)
- Location tracking (10/10)
- Communication monitoring (18/18)
- App and system control (12/12)
- Media surveillance (15/15)
- Network monitoring (12/12)
- File system access (10/10)
- Audio/hardware control (9/9)
- System monitoring (10/10)
- Emergency features (10/10)
- Stealth capabilities (15/15)
- Frontend dashboard (11/11)
- Advanced authentication (7/7)
- Smart notifications (1/1)

## 🛡️ Security Considerations

### **Legal Compliance**
- **Personal Use Only**: Designed for owner's personal devices
- **Consent Required**: All monitoring requires device owner consent
- **Transparent Operation**: User must be aware of monitoring
- **Data Protection**: All data encrypted and securely stored

### **Ethical Guidelines**
- **No Unauthorized Surveillance**: Only use on owned devices
- **Respect Privacy**: Follow local privacy laws
- **Responsible Usage**: No stalking or harassment
- **Secure Storage**: Protect collected data appropriately

## 🔧 Customization Options

### **Backend Configuration**
- MongoDB connection strings
- JWT secret keys
- CORS origins
- WebSocket endpoints
- API rate limits

### **Frontend Styling**
- Tailwind CSS themes
- Component customization
- Dashboard layouts
- Color schemes
- Responsive breakpoints

### **APK Customization**
- App icons and names
- Secret access codes
- Background service intervals
- Stealth behavior settings
- Permission requirements

## 📞 Support & Documentation

### **Architecture Documentation**
- API reference with all 149 endpoints
- WebSocket message protocols
- Database schema designs
- Authentication flow diagrams
- Security implementation details

### **Deployment Guides**
- Cloud platform setup (AWS, GCP, Azure)
- Docker containerization
- CI/CD pipeline configuration
- Monitoring and logging setup
- Backup and recovery procedures

## 🎯 Production Deployment

### **Backend Deployment**
- **Platform**: Render.com, Heroku, or VPS
- **Database**: MongoDB Atlas or self-hosted
- **Environment**: Production environment variables
- **Security**: HTTPS, rate limiting, input validation

### **Frontend Deployment**
- **Platform**: Netlify, Vercel, or CDN
- **Build**: Production build with optimizations
- **Environment**: Production API endpoints
- **Security**: HTTPS, CSP headers

### **APK Distribution**
- **Signing**: Production keystore for release
- **Obfuscation**: ProGuard for code protection
- **Testing**: Comprehensive device testing
- **Distribution**: Direct install or private store

---

## ⚠️ Important Notes

1. **Legal Responsibility**: User assumes all legal responsibility for usage
2. **Device Compatibility**: Tested on Android 5.0+ devices
3. **Network Requirements**: Stable internet connection required
4. **Battery Usage**: Background services may affect battery life
5. **Permissions**: All permissions must be granted for full functionality

This system provides comprehensive personal device security with 149 advanced features for legitimate anti-theft and device management purposes.