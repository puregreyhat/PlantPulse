# PlantPulse - IoT Sensor Dashboard 🌱

A modern, real-time IoT sensor monitoring dashboard built with Next.js 14 that displays live plant sensor data from ESP32 via HiveMQ Cloud MQTT broker.

![PlantPulse Dashboard](https://img.shields.io/badge/Next.js-14-black?style=flat&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=flat&logo=typescript)
![TailwindCSS](https://img.shields.io/badge/Tailwind-3-38bdf8?style=flat&logo=tailwindcss)

## ✨ Features

- **Real-time MQTT Updates**: Live sensor data streaming via WebSocket (WSS)
- **AI-Powered Recommendations**: Intelligent plant care suggestions using Google Gemini API
- **Beautiful Dashboard UI**: Dark mode interface with green accents matching the PlantPulse design
- **4 Sensor Metrics**:
  - 🌡️ Temperature (°C)
  - 💧 Humidity (%)
  - 🌱 Soil Moisture (%)
  - ☀️ Light Intensity (lx)
- **Smart AI Suggestions**: Real-time analysis with actionable advice based on sensor readings
- **Connection Status**: Visual indicator for MQTT connection state
- **Historical Charts**: All 4 sensors with 90-minute visualization
- **Responsive Design**: Works on desktop and mobile devices

## 🏗️ Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: TailwindCSS
- **MQTT Client**: mqtt.js (WebSocket support)
- **IoT Broker**: HiveMQ Cloud

## 📦 Installation

1. **Clone or navigate to the project directory**:
   ```bash
   cd PlantPulse
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure environment variables**:
   - Copy `.env.example` to `.env.local`:
     ```bash
     cp .env.example .env.local
     ```
   - Open `.env.local` and add your Google Gemini API key:
     ```
     GEMINI_API_KEY=your-actual-gemini-api-key
     ```

4. **Run the development server**:
   ```bash
   npm run dev
   ```

5. **Open your browser**:
   Navigate to [http://localhost:3000](http://localhost:3000)

## 🚀 Usage

Once the app is running:

1. The dashboard will automatically connect to the HiveMQ Cloud MQTT broker
2. It subscribes to the `esp32/sensors` topic
3. Live sensor data will be displayed as soon as your ESP32 publishes messages
4. The connection status is shown at the top of the dashboard

### Expected MQTT Message Format

Your ESP32 should publish JSON messages to `esp32/sensors` in this format:

```json
{
  "temperature": 23.8,
  "humidity": 42.0,
  "soilMoisture": 60,
  "lightIntensity": 0
}
```

## 📁 Project Structure

```
PlantPulse/
├── app/
│   ├── api/
│   │   └── ai-suggestions/
│   │       └── route.ts     # DeepSeek AI API endpoint
│   ├── layout.tsx           # Root layout with metadata
│   ├── page.tsx             # Main dashboard page
│   └── globals.css          # Global styles with Tailwind
├── hooks/
│   ├── useMqttClient.ts     # Custom MQTT hook for connection & subscriptions
│   └── useAiSuggestions.ts  # Custom hook for AI-powered suggestions
├── public/                  # Static assets (if needed)
├── .env.local               # Environment variables (create this)
├── .env.example             # Example environment variables
├── .eslintrc.json           # ESLint configuration
├── .gitignore               # Git ignore rules
├── next.config.js           # Next.js configuration
├── package.json             # Dependencies and scripts
├── postcss.config.mjs       # PostCSS configuration
├── tailwind.config.ts       # Tailwind CSS configuration
├── tsconfig.json            # TypeScript configuration
└── README.md                # This file
```

## 🔧 Configuration

### DeepSeek AI API

The project uses DeepSeek AI to provide intelligent plant care recommendations. To enable this feature:

1. Get your API key from [DeepSeek Platform](https://platform.deepseek.com/)
2. Add it to `.env.local`:
   ```
   DEEPSEEK_API_KEY=sk-your-actual-api-key
   ```

The AI analyzes your sensor data and provides:
- Personalized watering recommendations
- Humidity control suggestions
- Temperature management advice
- Light exposure optimization tips

### MQTT Broker Settings

The MQTT connection is configured in `hooks/useMqttClient.ts`:

```typescript
const BROKER_URL = 'wss://7a973b6283844a0da7918c06127281fd.s1.eu.hivemq.cloud:8884/mqtt';
const USERNAME = 'ESP8266';
const PASSWORD = 'ESP8266Connect';
const TOPIC = 'esp32/sensors';
```

**Note**: These credentials are for demonstration purposes. In production, consider using environment variables.

### Customization

- **Colors**: Modify `tailwind.config.ts` to change the color scheme
- **Sensor Thresholds**: Update the logic in `app/page.tsx` for AI suggestions
- **Chart History**: Adjust the chart data points in the dashboard component

## 🛠️ Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## 🌐 MQTT Connection Details

- **Protocol**: MQTT over WebSockets (WSS)
- **Port**: 8884
- **Clean Session**: true
- **Reconnect Period**: 5 seconds
- **Connect Timeout**: 30 seconds

## 📱 Features Overview

### Live Vitals Card
Displays real-time sensor readings with:
- Visual status indicator (Good/Needs Attention)
- Color-coded values
- Icon representations for each sensor

### AI-Powered Suggestions
Powered by DeepSeek AI, providing:
- **Holistic Analysis**: Considers ALL sensor readings together (temperature, humidity, soil moisture, light) to provide context-aware recommendations
- **Intelligent Recommendations**: Not just threshold-based alerts, but smart advice like:
  - "Your plant needs watering. The low soil moisture combined with high temperature may stress the plant."
  - "Consider increasing humidity. Low humidity with current light levels may cause leaf browning."
  - "Excellent conditions! Maintain current care routine for optimal growth."
- **Actionable Advice**: Clear, practical steps you can take immediately
- **Real-time Updates**: Automatically analyzes new sensor data every 2 seconds
- **Fallback Logic**: If API is unavailable, provides basic threshold-based suggestions
- **Visual Feedback**: Shows "Analyzing..." status and last update timestamp

**What makes AI better than simple rules?**
- Understands relationships between sensors (e.g., high temp + low humidity = water stress)
- Provides context-specific advice based on your plant's current state
- Learns patterns and suggests optimal ranges
- Gives encouraging, helpful guidance in natural language

### Sensor Charts
All 4 sensors now have real-time historical charts:
- **Soil Moisture Chart**: Full-width visualization with 90-minute history
- **Temperature Chart**: Tracks temperature trends over time (0-50°C range)
- **Humidity Chart**: Side-by-side display showing humidity patterns
- **Light Intensity Chart**: Side-by-side display tracking light exposure
- Animated bars with smooth transitions
- Real-time updates as new data arrives

## 🐛 Troubleshooting

### Connection Issues
- Verify your internet connection
- Check HiveMQ Cloud broker status
- Ensure the broker URL and credentials are correct
- Check browser console for WebSocket errors

### No Data Appearing
- Verify your ESP32 is publishing to the correct topic
- Check the JSON format matches the expected structure
- Open browser DevTools console to see incoming messages
- Ensure your ESP32 has internet connectivity

### Build Errors
- Delete `node_modules` and `.next` folders
- Run `npm install` again
- Clear npm cache: `npm cache clean --force`

## 🔒 Security Notes

This implementation uses client-side MQTT connection for simplicity. For production applications:
- Use environment variables for credentials
- Implement server-side MQTT client
- Add authentication/authorization
- Use secure WebSocket connections (WSS) - already implemented

## 📄 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Feel free to fork, modify, and use this project for your own IoT applications!

## 📞 Support

For issues or questions, please check:
- HiveMQ Cloud documentation
- Next.js 14 documentation
- mqtt.js GitHub repository

---

Built with ❤️ for the PlantPulse IoT ecosystem
