# Hi, I'm Ryan 👋

Welcome to my GitHub! I'm a Mathematics student at the University of Waterloo who loves building things with AI, from computer vision to web apps, mostly in Python and TypeScript. I'm looking for software engineering, AI and data internship and co-op roles, so feel free to reach out.

## Experience

- **[BHive](https://thebhive.ca/), Summer 2026 internship** (AI Data Engineer Intern, City of Brampton Economic Development Office, June to August 2026): I built an AI-assisted research and filtering workflow in Python, Java and Excel that screened 6,000+ Brampton companies for BHive's projects and sales priorities. I turned that research into a shared registry with industry, headcount, revenue and sources, so the team could filter prospects and build outreach lists. I also researched technology vendors in construction, healthcare, manufacturing and trucking, supported early talks with Procore, Rockwell Automation and SOTI, sent 300+ personalized outreach emails and helped onboard 50+ startups.

## Projects

- [Empyrean](https://github.com/richardlancs/Empyrean): AI-powered smart glasses for blind and low-vision people, built by our team of four in 36 hours at HackUMass XIV. A camera on the glasses tracks the wearer's fingertips, and when they touch something, a speaker says exactly what it is, down to the brand ("Heinz ketchup", not "bottle"). The glasses also sound an alarm when the wearer walks toward stairs, a drop or a vehicle, and keep a touch history so you can ask "where did I last touch the ketchup?". We built a 10-module real-time pipeline in Python (YOLO11, MediaPipe, OpenCV, Grok Vision, FastAPI, Tiger Data), fine-tuned YOLO11 on 8 custom objects to 0.885 mAP50, and named brands correctly 54 out of 60 times in a median of 435 ms. It has offline voices, a live dashboard and 330+ automated tests, and we pitched it to the SpaceX and Gemini track judges.
- [Ten Deep](https://ten-deep.vercel.app): an NBA drafting and season simulation game. You spin for a team season, draft a 10-man roster under a $200M salary cap where every player costs his real contract, then simulate an 82-game season and the playoffs. You can send a friend the same spins to beat your record, run a multi-season career, or draft live with up to 8 friends in a Party room. I built it with Expo (React Native) and TypeScript, and it runs on Vercel. Play it at [ten-deep.vercel.app](https://ten-deep.vercel.app).

## Currently working on

- **Deal or No Deal:** I'm building a football version of Deal or No Deal for game nights, played on one laptop. Two to five players build a starting XI over 11 rounds: each round hides 10 real footballers, rated by EA FC, in briefcases, and you open cases, take the banker's offers or say No Deal. A spinning wheel decides who picks the formation for everyone, and there are four modes: All Stars, Champions League, Premier League and Legends. It has a 3D studio, sound effects synthesised in the browser, keyboard controls, and a phone remote: scan a QR code and your phone becomes the dealer's controller over Wi-Fi. It's built with React, TypeScript, Vite and Three.js (React Three Fiber).
- **Render to Reason (working title):** Can an AI learn the real world from a copy of it? I'm rebuilding real mountain ranges in 3D, in the browser, and using them to teach a small vision-language model to look at a photo it has never seen and tell you which mountain is which. The first region is the Matterhorn and the peaks around it, and the pipeline is written to take any region after that.
  - **Who has this problem:** anyone teaching machines in a simulator and then trusting them in the real world. [Waymo](https://waymo.com/blog/2026/02/the-waymo-world-model-a-new-frontier-for-autonomous-driving-simulation) builds simulated worlds for its self-driving cars, and [NVIDIA](https://developer.nvidia.com/blog/closing-the-sim2real-gap-with-nvidia-isaac-sim-and-nvidia-isaac-replicator/) builds tools to close what it calls the sim2real gap: models that look great on synthetic images and then stumble on real ones. The other half is knowing where you are from what you see: [Skydio](https://pages.skydio.com/rs/784-TUF-591/images/skydio-autonomy-datasheet-x2-pg.pdf) drones navigate by camera when GPS drops out, and [Niantic Spatial](https://www.nianticspatial.com/blog/largegeospatialmodel) works out a phone's position from a single image. This project is a small, measurable version of both problems, in one of the hardest places to fake: the Alps.
  - **The world:** 960 km² of the Alps from 240 million elevation points, one every 2 metres, with real aerial photos, 291 named summits, 6,700+ trails and paths and 7,300+ buildings, plus a 40 km horizon of coarser terrain behind it. Python, NumPy, Rasterio and Shapely turn the raw survey data into terrain; Three.js, TypeScript and custom shaders draw it.
  - **The training data:** the world knows exactly where every summit is, so each rendered view comes with its own answer key: what's visible, what's hidden behind a ridge, what's closer. No hand labelling.
  - **The model:** QLoRA fine-tuning of a small open vision-language model with PyTorch, Hugging Face Transformers and PEFT, sized to fit one free Kaggle T4 GPU.
  - **The experiment:** I train the same model on five levels of realism, from bare grey terrain up to aerial colour, snow and forest, haze, then weather, and test every one on real photos. That shows which parts of a fake world actually carry over to the real one. It has to beat the untrained model, a blind model that never sees the photo, and a classical algorithm that matches skylines.
  - **The game:** the same world is playable. Walk it as a hiker, or tell an AI guide "take me to the Matterhorn" and it plans a route over the real trails with A* search. Point at a summit and ask "what's that one?", and the model I trained answers.
- **Personal site:** a portfolio to show my projects and experience. It's live at [ryansaini.vercel.app](https://ryansaini.vercel.app).
- Waterloo coursework in programming, algebra and calculus.

## Beyond code

- **Make-A-Wish Canada:** I'm a Youth Advisory Board member on STARboard, representing youth wish recipients across Canada. I've spoken with 100+ sponsors and helped with fundraising events that raised $50,000+ for wishes. Through Make-A-Wish I went to NBA All-Star 2026, where I interviewed Kevin Durant, Shai Gilgeous-Alexander, Adam Silver and Magic Johnson, and wrote a story on sports inclusion for Hemophilia Ontario.
- Logistics and operations at Bleeding Disorders Canada, running community events for 50+ families.

## Tools

Python, Java, TypeScript, JavaScript, HTML/CSS, React, Next.js, Tailwind CSS, Three.js, FastAPI, PyTorch, YOLO, OpenCV, MediaPipe, pandas, NumPy, Git and Vercel.

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ryanraisaini-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ryanraisaini)
[![Email](https://img.shields.io/badge/Email-ryansinquires%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:ryansinquires@gmail.com)
