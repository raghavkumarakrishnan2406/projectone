import 'package:flutter/material.dart';
import 'package:smooth_page_indicator/smooth_page_indicator.dart';
import 'package:webview_flutter/webview_flutter.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: const PreLaunchScreen(),
      theme: ThemeData(fontFamily: 'Inter'),
    );
  }
}

class PreLaunchScreen extends StatefulWidget {
  const PreLaunchScreen({super.key});

  @override
  State<PreLaunchScreen> createState() => _PreLaunchScreenState();
}

class _PreLaunchScreenState extends State<PreLaunchScreen> {
  final PageController _pageController = PageController();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.white,
      body: SafeArea(
        child: SingleChildScrollView(
          physics: const BouncingScrollPhysics(),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [
              // 🔵 Top Section
              Container(
                width: double.infinity,
                padding: const EdgeInsets.all(20),
                decoration: const BoxDecoration(color: Color(0xFF1A1B3A)),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Row(
                      children: [
                        Container(
                          width: 36,
                          height: 36,
                          decoration: BoxDecoration(
                            color: Colors.orange,
                            borderRadius: BorderRadius.circular(8),
                          ),
                          child: Center(
                            child: Image.asset(
                              'assets/png/homepage logo.png',
                              width: 20,
                              height: 20,
                              color: Colors.white,
                            ),
                          ),
                        ),
                        const SizedBox(width: 10),
                        const Text(
                          "Bumper Mandi",
                          style: TextStyle(
                            color: Colors.white,
                            fontSize: 18,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                      ],
                    ),
                    const SizedBox(height: 30),
                    Center(
                      child: Container(
                        padding: const EdgeInsets.symmetric(
                            vertical: 8, horizontal: 14),
                        decoration: BoxDecoration(
                          color: Color(0xFFEAC478),
                          borderRadius: BorderRadius.circular(20),
                        ),
                        child: const Text(
                          "Innovation and trust in every trade",
                          style: TextStyle(
                            color: Colors.black,
                            fontSize: 14,
                            fontWeight: FontWeight.w600,
                          ),
                        ),
                      ),
                    ),
                    const SizedBox(height: 30),
                    Center(
                      child: RichText(
                        textAlign: TextAlign.center,
                        text: TextSpan(
                          style: const TextStyle(
                              fontSize: 34, fontWeight: FontWeight.bold),
                          children: [
                            const TextSpan(
                                text: "The Future of\n",
                                style: TextStyle(color: Colors.white)),
                            TextSpan(
                                text: "Agri-Trade",
                                style: TextStyle(color: Color(0xFFEAC478))),
                          ],
                        ),
                      ),
                    ),
                    const SizedBox(height: 16),
                    const Center(
                      child: Text(
                        "Hassle-free digitalised process\nwith complete transparency",
                        textAlign: TextAlign.center,
                        style: TextStyle(color: Colors.white70, fontSize: 16),
                      ),
                    ),
                    const SizedBox(height: 30),
                  ],
                ),
              ),

              // 🔲 Cards Section
              Container(
                width: 360,
                height: 198,
                margin: const EdgeInsets.symmetric(vertical: 20),
                child: Row(
                  mainAxisAlignment: MainAxisAlignment.spaceBetween,
                  children: [
                    _floatingFixedCard(
                      title: "Schedule a\nVisit",
                      imagePath: 'assets/png/homepage logo.png',
                    ),
                    _floatingFixedCard(
                      title: "Add a\nRepresentative",
                      imagePath: 'assets/png/tractor logo.png',
                    ),
                  ],
                ),
              ),

              // 🟨 Why choose us
              Container(
                width: double.infinity,
                color: const Color(0xFFF6F6F6),
                padding: const EdgeInsets.all(20),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    const Text(
                      "Why choose us?",
                      style: TextStyle(
                        fontSize: 16,
                        fontWeight: FontWeight.w600,
                      ),
                    ),
                    const SizedBox(height: 10),
                    Container(
                      width: double.infinity,
                      padding: const EdgeInsets.all(16),
                      decoration: BoxDecoration(
                        color: Colors.white,
                        borderRadius: BorderRadius.circular(12),
                        boxShadow: [
                          BoxShadow(
                            color: Colors.black.withOpacity(0.05),
                            blurRadius: 6,
                            offset: const Offset(0, 3),
                          ),
                        ],
                      ),
                      child: const Text(
                        "Hassle-free digitalised process with complete transparency",
                        style: TextStyle(fontSize: 14),
                      ),
                    ),
                  ],
                ),
              ),

              // 🟦 Testimonials with line indicator
              Container(
                width: double.infinity,
                height: 486,
                margin: const EdgeInsets.symmetric(vertical: 20),
                padding: const EdgeInsets.all(20),
                color: Color(0xFF1A1B3A),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    const Text(
                      "What people say about us",
                      style: TextStyle(
                        color: Colors.white,
                        fontSize: 16,
                        fontWeight: FontWeight.w600,
                      ),
                    ),
                    const SizedBox(height: 20),

                    Expanded(
                      child: PageView(
                        controller: _pageController,
                        children: const [
                          Text(
                            "“E-Mandi se ab mobile par hi slot book karte hain, "
                                "safai aur grading badhiya hoti hai aur bhaav bhi theek milta hai. "
                                "Mehnat ka poora moolya mil raha hai.”\n\n\n– Bhanwar Lal Singh",
                            style:
                            TextStyle(color: Colors.white70, fontSize: 14),
                          ),
                          Text(
                            "“E-Mandi se ab mobile par hi slot book karte hain, "
                                "safai aur grading badhiya hoti hai aur bhaav bhi theek milta hai. "
                                "Mehnat ka poora moolya mil raha hai.”\n\n\n– Bhanwar Lal Singh",
                            style:
                            TextStyle(color: Colors.white70, fontSize: 14),
                          ),
                          Text(
                            "“E-Mandi se ab mobile par hi slot book karte hain, "
                                "safai aur grading badhiya hoti hai aur bhaav bhi theek milta hai. "
                                "Mehnat ka poora moolya mil raha hai.”\n\n\n– Bhanwar Lal Singh",
                            style:
                            TextStyle(color: Colors.white70, fontSize: 14),
                          ),
                        ],
                      ),
                    ),

                    const SizedBox(height: 20),

                    // 🔵 Line indicator
                    Center(
                      child: SmoothPageIndicator(
                        controller: _pageController,
                        count: 3,
                        effect: SlideEffect(
                          spacing: 8,
                          radius: 4,
                          dotWidth: 24,
                          dotHeight: 6,
                          paintStyle: PaintingStyle.fill,
                          activeDotColor: const Color(0xFFEAC478),
                          dotColor: const Color(0xFF2C2F5C),
                        ),
                      ),
                    ),
                  ],
                ),
              ),

              // 🟨 Blogs + FAQ
              Container(
                width: 360,
                height: 204,
                margin: const EdgeInsets.only(bottom: 30),
                child: Row(
                  mainAxisAlignment: MainAxisAlignment.spaceBetween,
                  children: [
                    _floatingFixedCard(
                      title: "BLOGS",
                      subtitle: "News • Tips • Trends",
                      imagePath: 'assets/png/blog.png',
                      width: 160,
                      height: 172,
                      emphasizeTitle: true,
                    ),
                    _floatingFixedCard(
                      title: "FAQ",
                      subtitle: "Simple • Clear • Helpful",
                      imagePath: 'assets/png/faq.png',
                      width: 160,
                      height: 172,
                      emphasizeTitle: true,
                    ),
                  ],
                ),
              ),

              // 📞 Contact
              Container(
                width: double.infinity,
                color: const Color(0xFFEAC478),
                padding: const EdgeInsets.all(20),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: const [
                    Text(
                      "Contact us",
                      style: TextStyle(
                        fontSize: 18,
                        fontWeight: FontWeight.bold,
                        color: Colors.black,
                      ),
                    ),
                    SizedBox(height: 10),
                    Text("+91 98765 43210"),
                    Text("bumpermandi@email.com"),
                    Text("Kota, Rajasthan"),
                  ],
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }

  // 📦 Fixed-size Floating Card with splash effect
  Widget _floatingFixedCard({
    required String title,
    required String imagePath,
    String? subtitle,
    double width = 160,
    double height = 172,
    bool emphasizeTitle = false,
  }) {
    return Material(
      color: Colors.transparent,
      elevation: 8,
      borderRadius: const BorderRadius.only(
        topLeft: Radius.circular(28),
        topRight: Radius.circular(28),
        bottomLeft: Radius.circular(18),
        bottomRight: Radius.circular(18),
      ),
      child: InkWell(
        splashColor: Colors.black.withOpacity(0.3),
        highlightColor: Colors.black.withOpacity(0.3),
        borderRadius: const BorderRadius.only(
          topLeft: Radius.circular(28),
          topRight: Radius.circular(28),
          bottomLeft: Radius.circular(18),
          bottomRight: Radius.circular(18),
        ),
        onTap: () {
          if (title == "BLOGS") {
            Navigator.push(
              context,
              MaterialPageRoute(
                builder: (_) => const WebViewScreen(
                  url: "https://en.wikipedia.org/wiki/Blog",
                  title: "BLOGS",
                ),
              ),
            );
          } else if (title == "FAQ") {
            Navigator.push(
              context,
              MaterialPageRoute(
                builder: (_) => const WebViewScreen(
                  url: "https://en.wikipedia.org/wiki/FAQ",
                  title: "FAQ",
                ),
              ),
            );
          } else if (title == "Schedule a\nVisit" ||
              title == "Add a\nRepresentative") {
            // ✅ Only ripple effect visible now
          }
        },
        child: Container(
          width: width,
          height: height,
          padding: const EdgeInsets.all(16),
          decoration: const BoxDecoration(
            color: Colors.white,
            borderRadius: BorderRadius.only(
              topLeft: Radius.circular(28),
              topRight: Radius.circular(28),
              bottomLeft: Radius.circular(18),
              bottomRight: Radius.circular(18),
            ),
          ),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            children: [
              Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    emphasizeTitle ? title.toUpperCase() : title,
                    style: TextStyle(
                      fontSize: 16,
                      fontWeight:
                      emphasizeTitle ? FontWeight.bold : FontWeight.w500,
                      color: Colors.black,
                    ),
                  ),
                  if (subtitle != null) ...[
                    const SizedBox(height: 4),
                    Text(
                      subtitle,
                      style: TextStyle(fontSize: 12, color: Colors.grey[600]),
                    ),
                  ],
                ],
              ),
              Align(
                alignment: Alignment.bottomRight,
                child: Image.asset(
                  imagePath,
                  width: 60,
                  height: 60,
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// 🌐 WebView Screen
class WebViewScreen extends StatefulWidget {
  final String url;
  final String title;

  const WebViewScreen({super.key, required this.url, required this.title});

  @override
  State<WebViewScreen> createState() => _WebViewScreenState();
}

class _WebViewScreenState extends State<WebViewScreen> {
  late final WebViewController _controller;

  @override
  void initState() {
    super.initState();
    _controller = WebViewController()
      ..setJavaScriptMode(JavaScriptMode.unrestricted)
      ..loadRequest(Uri.parse(widget.url));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: const Color(0xFF1A1B3A),
        title: Text(widget.title),
      ),
      body: WebViewWidget(controller: _controller),
    );
  }
}
