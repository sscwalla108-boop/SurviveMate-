# SurviveMate-
"SurviveMate एक ऑफलाइन सर्वाइवल गाइड ऐप है जो बिना इंटरनेट के भी आपकी मदद करता है। जंगल, आपातकाल या दूर-दराज़ इलाकों में ज़रूरी जानकारी जैसे पानी ढूँढना, दिशा पहचानना, साँप काटने पर उपाय और आग जलाने के तरीक़े — सब कुछ इस ऐप में मिलेगा।   जब नेटवर्क न हो और मदद दूर हो — SurviveMate बने आपका सबसे भरोसेमंद साथी।
lib/
 ├── main.dart
 ├── screens/
 │    ├── home_screen.dart
 │    ├── tips_screen.dart
 │    ├── voice_screen.dart
 │    ├── camera_screen.dart
 │    └── health_screen.dart
 ├── data/
 │    └── survival_tips.dart
 ├── models/
 │    ├── dummy_health_model.dart
 │    └── dummy_image_model.dart
assets/
 └── tflite/
      └── dummy_model.tflite
pubspec.yaml
https://github.com/sscwalla108-boop/SurviveMate-.gitlib/
│
├── main.dart
├── screens/
│   ├── home_screen.dart
│   ├── tips_screen.dart
│   ├── voice_screen.dart
│   ├── camera_screen.dart
│   ├── health_screen.dart
│
├── data/
│   └── survival_tips.dart
│
├── services/
│   ├── image_recognition.dart
│   ├── symptom_checker.dart
│
└── widgets/
    └── tip_card.dart
name: survive_mate
description: Offline Survival Guide App - SurviveMate
version: 1.0.0

environment:
  sdk: ">=3.0.0 <4.0.0"

dependencies:
  flutter:
    sdk: flutter
  tflite_flutter: ^0.10.3
  speech_to_text: ^6.6.0
  path_provider: ^2.1.3
  image_picker: ^1.0.8
  flutter_tts: ^3.8.0

dev_dependencies:
  flutter_test:
    sdk: flutter

flutter:
  uses-material-design: true
  assets:
    - assets/models/
    - assets/images/
import 'package:flutter/material.dart';
import 'screens/home_screen.dart';

void main() {
  runApp(SurviveMateApp());
}

class SurviveMateApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'SurviveMate',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        primarySwatch: Colors.green,
        scaffoldBackgroundColor: Colors.grey[100],
      ),
      home: HomeScreen(),
    );
  }
}
import 'package:flutter/material.dart';
import 'tips_screen.dart';
import 'voice_screen.dart';
import 'camera_screen.dart';
import 'health_screen.dart';

class HomeScreen extends StatelessWidget {
  final List<Map<String, dynamic>> features = [
    {'title': 'Survival Guide', 'icon': Icons.menu_book, 'screen': TipsScreen()},
    {'title': 'Voice Assistant', 'icon': Icons.mic, 'screen': VoiceScreen()},
    {'title': 'Identify Plants/Animals', 'icon': Icons.camera_alt, 'screen': CameraScreen()},
    {'title': 'Health Checker', 'icon': Icons.healing, 'screen': HealthScreen()},
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('SurviveMate')),
      body: GridView.builder(
        padding: EdgeInsets.all(16),
        itemCount: features.length,
        gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 2, childAspectRatio: 1, crossAxisSpacing: 12, mainAxisSpacing: 12),
        itemBuilder: (context, index) {
          final f = features[index];
          return GestureDetector(
            onTap: () => Navigator.push(
              context, MaterialPageRoute(builder: (_) => f['screen'])),
            child: Card(
              color: Colors.green[100],
              elevation: 4,
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  Icon(f['icon'], size: 50, color: Colors.green[800]),
                  SizedBox(height: 8),
                  Text(f['title'], style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
                ],
              ),
            ),
          );
        },
      ),
    );
  }
}
import 'package:flutter/material.dart';
import '../data/survival_tips.dart';
import '../widgets/tip_card.dart';

class TipsScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Offline Survival Guide")),
      body: ListView.builder(
        itemCount: survivalTips.length,
        itemBuilder: (context, index) {
          final tip = survivalTips[index];
          return TipCard(title: tip['title']!, description: tip['description']!);
        },
      ),
    );
  }
}
final List<Map<String, String>> survivalTips = [
  {
    "title": "Find Water",
    "description": "Look for green vegetation or animal tracks that may lead to water sources."
  },
  {
    "title": "Build a Fire",
    "description": "Gather dry wood and use flint or matches to start a small controlled fire."
  },
  {
    "title": "Treat Snake Bite",
    "description": "Stay calm, immobilize the limb, and avoid cutting or sucking the wound."
  },
  {
    "title": "Navigation without Compass",
    "description": "Use the sun, stars, or natural signs like moss on trees for direction."
  },
];
import 'package:flutter/material.dart';

class TipCard extends StatelessWidget {
  final String title;
  final String description;

  const TipCard({required this.title, required this.description});

  @override
  Widget build(BuildContext context) {
    return Card(
      margin: EdgeInsets.all(8),
      elevation: 3,
      child: ListTile(
        title: Text(title, style: TextStyle(fontWeight: FontWeight.bold)),
        subtitle: Text(description),
      ),
    );
  }
}
import 'package:flutter/material.dart';
import 'package:speech_to_text/speech_to_text.dart' as stt;

class VoiceScreen extends StatefulWidget {
  @override
  _VoiceScreenState createState() => _VoiceScreenState();
}

class _VoiceScreenState extends State<VoiceScreen> {
  stt.SpeechToText speech = stt.SpeechToText();
  bool isListening = false;
  String text = "Tap mic and ask survival question...";

  void listen() async {
    if (!isListening) {
      bool available = await speech.initialize();
      if (available) {
        setState(() => isListening = true);
        speech.listen(onResult: (result) {
          setState(() {
            text = result.recognizedWords;
          });
        });
      }
    } else {
      setState(() => isListening = false);
      speech.stop();
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Voice Assistant")),
      body: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          children: [
            Expanded(child: Center(child: Text(text, style: TextStyle(fontSize: 18)))),
            FloatingActionButton(
              backgroundColor: Colors.green,
              onPressed: listen,
              child: Icon(isListening ? Icons.stop : Icons.mic),
            )
          ],
        ),
      ),
    );
  }
}
import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';
import '../services/image_recognition.dart';

class CameraScreen extends StatefulWidget {
  @override
  _CameraScreenState createState() => _CameraScreenState();
}

class _CameraScreenState extends State<CameraScreen> {
  String result = "No image analyzed yet";

  Future<void> pickImage() async {
    final picker = ImagePicker();
    final image = await picker.pickImage(source: ImageSource.camera);
    if (image == null) return;

    final prediction = await ImageRecognitionService().analyzeImage(image.path);
    setState(() => result = prediction);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Identify Plant/Animal")),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(result, textAlign: TextAlign.center),
            SizedBox(height: 20),
            ElevatedButton.icon(
              onPressed: pickImage,
              icon: Icon(Icons.camera_alt),
              label: Text("Capture Image"),
            ),
          ],
        ),
      ),
    );
  }
}
class ImageRecognitionService {
  Future<String> analyzeImage(String imagePath) async {
    // In real app, load TFLite model and process image.
    await Future.delayed(Duration(seconds: 2));
    return "Identified: Possibly a wild plant (dummy result)";
  }
}
import 'package:flutter/material.dart';
import '../services/symptom_checker.dart';

class HealthScreen extends StatefulWidget {
  @override
  _HealthScreenState createState() => _HealthScreenState();
}

class _HealthScreenState extends State<HealthScreen> {
  final controller = TextEditingController();
  String suggestion = "";

  void checkSymptoms() {
    final s = SymptomChecker().getSuggestion(controller.text);
    setState(() => suggestion = s);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Health Symptom Checker")),
      body: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          children: [
            TextField(
              controller: controller,
              decoration: InputDecoration(
                labelText: "Enter your symptom (e.g. fever, headache)",
                border: OutlineInputBorder(),
              ),
            ),
            SizedBox(height: 12),
            ElevatedButton(
              onPressed: checkSymptoms,
              child: Text("Get Suggestion"),
            ),
            SizedBox(height: 20),
            Text(suggestion, style: TextStyle(fontSize: 16, color: Colors.black87)),
          ],
        ),
      ),
    );
  }
}
class SymptomChecker {
  String getSuggestion(String symptom) {
    final s = symptom.toLowerCase();
    if (s.contains("fever")) return "You may need rest and hydration. If persists, seek help.";
    if (s.contains("snake")) return "Keep calm and immobilize affected area. Avoid cutting or sucking the wound.";
    if (s.contains("pain")) return "Try to rest, stretch lightly. Persistent pain needs medical care.";
    return "No specific suggestion found. Stay safe and monitor your condition.";
  }
}
