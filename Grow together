
import React, { useEffect, useRef, useState } from "react";
import { createClient } from "@supabase/supabase-js";
import { motion, AnimatePresence } from "framer-motion";
import "./App.css";

const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY
);

const PASSWORD = "@DYS_forever143";

const doors = [
  { title: "Haan ❤️", id: 1 },
  { title: "Mujhe thoda waqt chahiye", id: 2 },
  { title: "Chalo ek nayi kahani shuru karein ✨", id: 3 }
];

const future = [
  {
    year: "THE BEGINNING",
    title: "Two paths. One destination.",
    text: "Every great story starts somewhere.",
    video: "/videos/meeting.mp4"
  },
  {
    year: "YEAR 1",
    title: "GOLD - I",
    text: "The launch of a futuristic technology company.",
    video: "/videos/gold.mp4"
  },
  {
    year: "YEAR 2",
    title: "A billion-dollar vision",
    text: "Yash begins building a global technology empire.",
    video: "/videos/business.mp4"
  },
  {
    year: "YEAR 3",
    title: "A Royal Wedding",
    text: "A beautiful celebration and a new chapter.",
    video: "/videos/wedding.mp4"
  },
  {
    year: "YEAR 4",
    title: "Our Little Princess",
    text: "A baby girl joins the family.",
    video: "/videos/daughter.mp4"
  },
  {
    year: "YEAR 5",
    title: "Organic 3D Printing",
    text: "A revolutionary engineering project.",
    video: "/videos/printer.mp4"
  },
  {
    year: "YEAR 6",
    title: "Our Little Prince",
    text: "A baby boy joins the family.",
    video: "/videos/son.mp4"
  },
  {
    year: "YEAR 7",
    title: "The Iron Man Project",
    text: "A futuristic wearable engineering project.",
    video: "/videos/armor.mp4"
  },
  {
    year: "YEAR 8",
    title: "Space Mining",
    text: "A new mission beyond Earth.",
    video: "/videos/space.mp4"
  },
  {
    year: "THE EMPIRE",
    title: "A trillion-dollar dream",
    text: "A fictional future of extraordinary innovation.",
    video: "/videos/empire.mp4"
  },
  {
    year: "AGE 40",
    title: "Beyond the Stars",
    text: "An imaginary first encounter with extraterrestrial life.",
    video: "/videos/aliens.mp4"
  }
];

export default function App() {
  const [user, setUser] = useState(null);
  const [email, setEmail] = useState("");
  const [loginPassword, setLoginPassword] = useState("");
  const [accessPassword, setAccessPassword] = useState("");
  const [stage, setStage] = useState("login");
  const [choice, setChoice] = useState(null);
  const [current, setCurrent] = useState(-1);
  const [consent, setConsent] = useState(false);
  const videoRef = useRef(null);

  useEffect(() => {
    supabase.auth.getSession().then(({ data }) => {
      if (data.session) setUser(data.session.user);
    });

    const { data: listener } = supabase.auth.onAuthStateChange(
      (_event, session) => setUser(session?.user ?? null)
    );

    return () => listener.subscription.unsubscribe();
  }, []);

  async function authenticate(e) {
    e.preventDefault();

    const { data, error } = await supabase.auth.signInWithPassword({
      email: email.trim(),
      password: loginPassword
    });

    if (error) {
      alert(error.message);
      return;
    }

    setUser(data.user);
    setStage("access");
  }

  function enterExperience(e) {
    e.preventDefault();

    if (accessPassword !== PASSWORD) {
      alert("Incorrect access password.");
      return;
    }

    setStage("intro");
  }

  function startStory(selected) {
    setChoice(selected);
    setStage("route");
  }

  function startFuture() {
    setCurrent(0);
    setStage("future");
  }

  function nextScene() {
    setCurrent(index =>
      Math.min(index + 1, future.length - 1)
    );
  }

  useEffect(() => {
    if (stage !== "future" || current < 0) return;

    const timer = setTimeout(() => {
      setCurrent(index =>
        Math.min(index + 1, future.length - 1)
      );
    }, 12000);

    return () => clearTimeout(timer);
  }, [stage, current]);

  async function logout() {
    await supabase.auth.signOut();
    setUser(null);
    setStage("login");
  }

  return (
    <main className="app">

      <AnimatePresence mode="wait">

        {stage === "login" && (
          <motion.section
            className="login screen"
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
          >
            <div className="login-box">
              <div className="brand">DYS</div>
              <span className="eyebrow">A PRIVATE EXPERIENCE</span>
              <h1>Some stories are special.</h1>
              <p>Enter your details to begin.</p>

              <form onSubmit={authenticate}>
                <input
                  type="email"
                  placeholder="Gmail address"
                  value={email}
                  onChange={e => setEmail(e.target.value)}
                  required
                />
                <input
                  type="password"
                  placeholder="Account password"
                  value={loginPassword}
                  onChange={e => setLoginPassword(e.target.value)}
                  required
                />
                <button className="gold-btn">
                  CONTINUE →
                </button>
              </form>
            </div>
          </motion.section>
        )}

        {stage === "access" && (
          <motion.section className="screen login">
            <div className="login-box">
              <div className="brand">DYS</div>
              <h1>One more thing...</h1>
              <p>Enter the private experience password.</p>
              <form onSubmit={enterExperience}>
                <input
                  type="password"
                  placeholder="Experience password"
                  value={accessPassword}
                  onChange={e => setAccessPassword(e.target.value)}
                  required
                />
                <button className="gold-btn">
                  UNLOCK EXPERIENCE
                </button>
              </form>
            </div>
          </motion.section>
        )}

        {stage === "intro" && (
          <motion.section className="intro screen">
            <video
              className="background-video"
              src="/videos/intro.mp4"
              autoPlay
              muted
              playsInline
              loop
            />
            <div className="dark-overlay"/>
            <div className="intro-content">
              <span>WELCOME TO A DIFFERENT WORLD</span>
              <h1>A Journey Beyond Imagination</h1>
              <p>Every door leads to a destination.</p>
              <button
                className="gold-btn"
                onClick={() => setStage("doors")}
              >
                BEGIN THE JOURNEY
              </button>
            </div>
          </motion.section>
        )}

        {stage === "doors" && (
          <motion.section className="door-screen screen">
            <div className="door-heading">
              <span>YOUR DECISION</span>
              <h1>Which door will you choose?</h1>
              <p>Take your time. Every choice matters.</p>
            </div>

            <div className="door-grid">
              {doors.map((door, i) => (
                <motion.button
                  key={door.id}
                  className="royal-door"
                  initial={{ opacity: 0, y: 70 }}
                  animate={{ opacity: 1, y: 0 }}
                  transition={{ delay: i * 0.5 }}
                  onClick={() => startStory(door.title)}
                >
                  <span className="door-number">
                    0{door.id}
                  </span>
                  <div className="door-art">
                    <div className="door-handle"/>
                  </div>
                  <strong>{door.title}</strong>
                </motion.button>
              ))}
            </div>

            <button
              className="small-no"
              onClick={() => startStory("No")}
            >
              No
            </button>
          </motion.section>
        )}

        {stage === "route" && (
          <motion.section className="route-screen screen">
            <div className="route-background"/>
            <div className="route-content">
              <span>THE DESTINATION IS THE SAME</span>
              <h1>Every path has a story.</h1>
              <p>{choice}</p>

              <div className="route-map">
                <div className="route-line line-one"/>
                <div className="route-line line-two"/>
                <div className="route-line line-three"/>
                <div className="route-point p1">DOOR 01</div>
                <div className="route-point p2">DOOR 02</div>
                <div className="route-point p3">DOOR 03</div>
                <div className="route-point destination">
                  YASH SONI
                </div>
              </div>

              <video
                className="meeting-video"
                src="/videos/walk-meeting.mp4"
                autoPlay
                muted
                playsInline
                onEnded={startFuture}
              />

              <button
                className="gold-btn"
                onClick={startFuture}
              >
                CONTINUE →
              </button>
            </div>
          </motion.section>
        )}

        {stage === "future" && (
          <motion.section className="future-screen screen">
            <div className="cinema-top">
              <span>YASH SONI × DHARA</span>
              <span>OUR IMAGINED FUTURE</span>
            </div>

            {current === 0 ? (
              <div className="hug-sequence">
                <video
                  ref={videoRef}
                  className="full-video"
                  src="/videos/hug-wide.mp4"
                  autoPlay
                  muted
                  playsInline
                  onEnded={() => setCurrent(1)}
                />
                <div className="hug-label">
                  A MOMENT TO REMEMBER
                </div>
              </div>
            ) : current === 1 ? (
              <div className="hug-sequence">
                <video
                  className="full-video"
                  src="/videos/hug-side.mp4"
                  autoPlay
                  muted
                  playsInline
                  onEnded={() => setCurrent(2)}
                />
              </div>
            ) : current === 2 ? (
              <div className="hug-sequence">
                <video
                  className="full-video"
                  src="/videos/hug-front.mp4"
                  autoPlay
                  muted
                  playsInline
                  onEnded={() => setCurrent(3)}
                />
              </div>
            ) : current === 3 ? (
              <div className="hug-sequence">
                <video
                  className="full-video"
                  src="/videos/hug-drone.mp4"
                  autoPlay
                  muted
                  playsInline
                  onEnded={() => setCurrent(4)}
                />
              </div>
            ) : (
              <AnimatePresence mode="wait">
                <motion.div
                  key={current}
                  className="future-scene"
                  initial={{ opacity: 0 }}
                  animate={{ opacity: 1 }}
                  exit={{ opacity: 0 }}
                  transition={{ duration: 2 }}
                >
                  <video
                    className="full-video"
                    src={future[current - 4]?.video}
                    autoPlay
                    muted
                    playsInline
                    loop
                  />

                  <div className="scene-overlay">
                    <span>{future[current - 4]?.year}</span>
                    <h1>{future[current - 4]?.title}</h1>
                    <p>{future[current - 4]?.text}</p>
                    <button
                      className="gold-btn"
                      onClick={nextScene}
                    >
                      NEXT CHAPTER →
                    </button>
                  </div>
                </motion.div>
              </AnimatePresence>
            )}

            <div className="cinema-bottom">
              <span>MADE BY YASH SONI</span>
              <span>{Math.min(current + 1, future.length)}/
                {future.length}</span>
            </div>
          </motion.section>
        )}

      </AnimatePresence>

      <footer>Made by Yash Soni for Dhara ❤️</footer>
    </main>
  );
}



@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Montserrat:wght@300;400;500;600;700&display=swap');

* {
  box-sizing: border-box;
}

html, body, #root {
  margin: 0;
  min-height: 100%;
  width: 100%;
  background: #08090d;
}

body {
  font-family: 'Montserrat', sans-serif;
  color: #fff;
}

button, input {
  font: inherit;
}

button {
  cursor: pointer;
}

.app {
  min-height: 100vh;
  background: #08090d;
  overflow: hidden;
}

.screen {
  min-height: 100vh;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.login {
  background:
    linear-gradient(120deg, rgba(0,0,0,.85), rgba(12,10,15,.6)),
    url('/images/royal-house.jpg') center/cover;
}

.login-box {
  position: relative;
  z-index: 2;
  width: min(430px, 90%);
  padding: 48px 35px;
  text-align: center;
  background: rgba(10,10,14,.78);
  border: 1px solid rgba(215,177,100,.4);
  border-radius: 8px;
  backdrop-filter: blur(20px);
  box-shadow: 0 25px 100px #000;
}

.brand {
  font-family: 'Cormorant Garamond', serif;
  font-size: 58px;
  letter-spacing: 10px;
  color: #dfbd79;
}

.eyebrow, .door-heading > span {
  color: #d9b66f;
  letter-spacing: 4px;
  font-size: 10px;
}

.login-box h1, .intro-content h1,
.door-heading h1, .route-content h1 {
  font-family: 'Cormorant Garamond', serif;
  font-weight: 500;
  font-size: clamp(36px, 5vw, 64px);
}

.login-box p {
  color: #aaa;
  font-size: 13px;
  margin-bottom: 28px;
}

.login-box form {
  display: grid;
  gap: 14px;
}

.login-box input {
  padding: 17px;
  background: #17171d;
  color: white;
  border: 1px solid #44404a;
  border-radius: 3px;
  outline: none;
}

.login-box input:focus {
  border-color: #d9b66f;
}

.gold-btn {
  padding: 17px 25px;
  border: 1px solid #dfbd79;
  color: #18120b;
  background: linear-gradient(120deg, #b68a42, #f4dc9f, #b68a42);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
  transition: .3s;
}

.gold-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 35px #c99b4a55;
}

.background-video, .full-video,
.meeting-video {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.dark-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, #08090de8, #08090d55);
}

.intro-content {
  position: relative;
  z-index: 2;
  max-width: 800px;
  padding: 30px;
  text-align: center;
}

.intro-content > span {
  color: #e2c48d;
  letter-spacing: 5px;
  font-size: 11px;
}

.intro-content p {
  color: #ccc;
  margin-bottom: 40px;
}

.door-screen {
  display: block;
  padding: 90px 5vw;
  background:
    linear-gradient(#08090dbb,#08090de8),
    url('/images/royal-house.jpg') center/cover fixed;
}

.door-heading {
  text-align: center;
  margin-bottom: 65px;
}

.door-heading h1 {
  margin: 15px 0;
}

.door-heading p {
  color: #aaa;
}

.door-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  max-width: 1100px;
  gap: 30px;
  margin: auto;
}

.royal-door {
  color: white;
  background: transparent;
  border: 0;
  text-align: center;
}

.door-art {
  height: 330px;
  max-width: 260px;
  margin: auto;
  position: relative;
  border: 8px double #c49b56;
  border-radius: 125px 125px 0 0;
  background:
    linear-gradient(90deg,#21180f,#77532c,#25190e);
  box-shadow:
    inset 0 0 30px #000,
    0 0 35px #d4aa5b33;
  transition: .6s;
}

.royal-door:hover .door-art {
  transform: perspective(700px) rotateY(-12deg);
  box-shadow: 0 0 55px #e2bc7855;
}

.door-art::before {
  content: "";
  position: absolute;
  inset: 18px;
  border: 2px solid #d5ae6a;
  border-radius: 115px 115px 0 0;
}

.door-handle {
  position: absolute;
  top: 55%;
  right: 25px;
  height: 12px;
  width: 12px;
  border-radius: 50%;
  background: #eac67e;
}

.royal-door strong {
  display: block;
  margin-top: 22px;
  font-family: 'Cormorant Garamond', serif;
  font-size: 22px;
}

.door-number {
  display: block;
  color: #d8b779;
  margin-bottom: 12px;
  letter-spacing: 4px;
}

.small-no {
  display: block;
  margin: 65px auto 0;
  color: #aaa;
  background: transparent;
  border: 1px solid #514c47;
  padding: 8px 17px;
  font-size: 10px;
  opacity: .45;
}

.small-no:hover {
  opacity: 1;
}

.route-screen {
  background: #101219;
}

.route-background {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(#090b10bb,#090b10ee),
    url('/images/garden-road.jpg') center/cover;
}

.route-content {
  position: relative;
  z-index: 2;
  width: 100%;
  min-height: 100vh;
  padding: 50px 20px;
  text-align: center;
}

.route-content > span {
  color: #d7b675;
  letter-spacing: 4px;
  font-size: 10px;
}

.route-map {
  height: 300px;
  max-width: 700px;
  margin: 40px auto;
  position: relative;
}

.route-line {
  position: absolute;
  height: 2px;
  width: 42%;
  left: 29%;
  background: linear-gradient(90deg, transparent, #eac87f, transparent);
  transform-origin: left;
}

.line-one {
  top: 30%;
  transform: rotate(25deg);
}

.line-two {
  top: 50%;
}

.line-three {
  top: 70%;
  transform: rotate(-25deg);
}

.route-point {
  position: absolute;
  padding: 10px;
  color: #e6c68b;
  border: 1px solid #c4a66c;
  background: #17171d;
  font-size: 10px;
}

.p1 { top: 17%; left: 4%; }
.p2 { top: 45%; left: 4%; }
.p3 { top: 73%; left: 4%; }

.destination {
  right: 0;
  top: 43%;
  padding: 20px;
  border-radius: 50%;
  box-shadow: 0 0 35px #d7b67566;
}

.meeting-video {
  position: relative;
  display: block;
  width: min(900px, 95%);
  height: 400px;
  margin: auto;
  border: 1px solid #b99b63;
  object-fit: cover;
}

.future-screen {
  background: #050609;
}

.cinema-top, .cinema-bottom {
  position: absolute;
  z-index: 5;
  left: 0;
  right: 0;
  padding: 25px 35px;
  display: flex;
  justify-content: space-between;
  color: #e1c18a;
  letter-spacing: 3px;
  font-size: 10px;
}

.cinema-top { top: 0; }
.cinema-bottom { bottom: 0; }

.hug-sequence, .future-scene {
  position: absolute;
  inset: 0;
  background: #050609;
  overflow: hidden;
}

.full-video {
  object-fit: cover;
}

.hug-label {
  position: absolute;
  z-index: 2;
  bottom: 13%;
  width: 100%;
  text-align: center;
  color: #fff;
  letter-spacing: 5px;
  font-size: 12px;
  text-shadow: 0 3px 15px #000;
}

.scene-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 30px;
  background: linear-gradient(0deg,#050609dd,transparent 80%);
}

.scene-overlay span {
  color: #e4c487;
  letter-spacing: 5px;
}

.scene-overlay h1 {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(45px, 7vw, 90px);
  font-weight: 500;
}

.scene-overlay p {
  max-width: 600px;
  line-height: 1.9;
  color: #eee;
}

footer {
  position: fixed;
  z-index: 10;
  bottom: 9px;
  left: 0;
  right: 0;
  text-align: center;
  font-size: 10px;
  letter-spacing: 2px;
  color: #d9bc86;
  pointer-events: none;
}

@media(max-width: 700px) {
  .door-grid {
    grid-template-columns: 1fr;
    gap: 45px;
  }

  .door-art {
    height: 260px;
    width: 200px;
  }

  .door-screen {
    padding: 55px 20px;
  }

  .cinema-top, .cinema-bottom {
    padding: 15px;
    font-size: 8px;
    letter-spacing: 1px;
  }

  .meeting-video {
    height: 250px;
  }

  .route-map {
    height: 230px;
  }
}


import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

ReactDOM.createRoot(
  document.getElementById("root")
).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);

npm install framer-motion @supabase/supabase-js

VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

Math.min(index + 1, future.length - 1)

Math.min(index + 1, future.length + 3)

import React, { useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
import { createClient } from "@supabase/supabase-js";
import { motion, AnimatePresence } from "framer-motion";

const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL || "",
  import.meta.env.VITE_SUPABASE_ANON_KEY || ""
);

const ACCESS_PASSWORD = "@DYS_forever143";

const doors = [
  "Haan ❤️",
  "Mujhe thoda waqt chahiye",
  "Chalo ek nayi kahani shuru karein ✨"
];

const scenes = [
  ["YEAR 1", "GOLD - I", "A futuristic technology company begins.", "gold.mp4"],
  ["YEAR 2", "A Billion-Dollar Vision", "A growing technology empire.", "business.mp4"],
  ["YEAR 3", "A Royal Wedding", "A beautiful new chapter together.", "wedding.mp4"],
  ["YEAR 4", "Our Little Princess", "A baby girl joins the family.", "daughter.mp4"],
  ["YEAR 5", "Organic 3D Printing", "A revolutionary engineering project.", "printer.mp4"],
  ["YEAR 6", "Our Little Prince", "A baby boy joins the family.", "son.mp4"],
  ["YEAR 7", "The Iron Man Project", "A futuristic engineering dream.", "armor.mp4"],
  ["YEAR 8", "Space Mining", "A mission beyond Earth.", "space.mp4"],
  ["THE EMPIRE", "A Trillion-Dollar Dream", "A fictional future of innovation.", "empire.mp4"],
  ["AGE 40", "Beyond the Stars", "An imaginary encounter with extraterrestrial life.", "aliens.mp4"]
];

function App() {
  const [stage, setStage] = useState("login");
  const [email, setEmail] = useState("");
  const [accountPassword, setAccountPassword] = useState("");
  const [password, setPassword] = useState("");
  const [choice, setChoice] = useState("");
  const [chapter, setChapter] = useState(-4);
  const [loggedIn, setLoggedIn] = useState(false);
  const [error, setError] = useState("");

  useEffect(() => {
    if (chapter < 0 || chapter >= scenes.length) return;

    const timer = setTimeout(() => {
      setChapter(c => c + 1);
    }, 12000);

    return () => clearTimeout(timer);
  }, [chapter]);

  async function login(e) {
    e.preventDefault();
    setError("");

    const { data, error } = await supabase.auth.signInWithPassword({
      email: email.trim(),
      password: accountPassword
    });

    if (error) {
      setError(error.message);
      return;
    }

    setLoggedIn(true);
    setStage("access");
  }

  function unlock(e) {
    e.preventDefault();

    if (password !== ACCESS_PASSWORD) {
      setError("Incorrect experience password.");
      return;
    }

    setError("");
    setStage("intro");
  }

  function chooseDoor(value) {
    setChoice(value);
    setStage("route");
  }

  function beginFuture() {
    setChapter(-4);
    setStage("cinema");
  }

  function nextChapter() {
    setChapter(c => Math.min(c + 1, scenes.length - 1));
  }

  async function logout() {
    await supabase.auth.signOut();
    setLoggedIn(false);
    setStage("login");
  }

  const video = (name, props = {}) => (
    <video
      key={name}
      className="fullVideo"
      src={`/videos/${name}`}
      autoPlay
      muted
      playsInline
      {...props}
    />
  );

  return (
    <div className="app">

      <AnimatePresence mode="wait">

        {stage === "login" && (
          <motion.section className="screen login"
            initial={{opacity:0}} animate={{opacity:1}} exit={{opacity:0}}>
            <div className="glass">
              <div className="logo">DYS</div>
              <span>PRIVATE EXPERIENCE</span>
              <h1>Some stories are special.</h1>
              <p>Enter your account details.</p>

              <form onSubmit={login}>
                <input type="email" placeholder="Gmail address"
                  value={email} onChange={e=>setEmail(e.target.value)} required/>
                <input type="password" placeholder="Account password"
                  value={accountPassword}
                  onChange={e=>setAccountPassword(e.target.value)} required/>
                <button className="gold">CONTINUE →</button>
              </form>
              {error && <p className="error">{error}</p>}
            </div>
          </motion.section>
        )}

        {stage === "access" && (
          <motion.section className="screen login">
            <div className="glass">
              <div className="logo">DYS</div>
              <h1>One more thing...</h1>
              <p>Enter the experience password.</p>
              <form onSubmit={unlock}>
                <input type="password" placeholder="Password"
                  value={password} onChange={e=>setPassword(e.target.value)} required/>
                <button className="gold">UNLOCK EXPERIENCE</button>
              </form>
              {error && <p className="error">{error}</p>}
            </div>
          </motion.section>
        )}

        {stage === "intro" && (
          <motion.section className="screen intro">
            {video("intro.mp4", {loop:true})}
            <div className="overlay"/>
            <div className="center">
              <span>WELCOME TO A DIFFERENT WORLD</span>
              <h1>A Journey Beyond Imagination</h1>
              <p>Every door leads to a destination.</p>
              <button className="gold" onClick={()=>setStage("doors")}>
                BEGIN THE JOURNEY →
              </button>
            </div>
          </motion.section>
        )}

        {stage === "doors" && (
          <motion.section className="screen doors">
            <div className="doorTitle">
              <span>YOUR DECISION</span>
              <h1>Which door will you choose?</h1>
              <p>Take your time. Every choice matters.</p>
            </div>

            <div className="doorGrid">
              {doors.map((d,i)=>(
                <motion.button key={i} className="door"
                  initial={{opacity:0,y:60}}
                  animate={{opacity:1,y:0}}
                  transition={{delay:i*.5}}
                  onClick={()=>chooseDoor(d)}>
                  <span className="doorNum">0{i+1}</span>
                  <div className="doorArt">
                    <div className="handle"/>
                  </div>
                  <strong>{d}</strong>
                </motion.button>
              ))}
            </div>

            <button className="no" onClick={()=>chooseDoor("No")}>No</button>
          </motion.section>
        )}

        {stage === "route" && (
          <motion.section className="screen route">
            <div className="overlay"/>
            <div className="routeContent">
              <span>THE JOURNEY</span>
              <h1>Every path leads to one destination.</h1>
              <p>{choice}</p>
              <div className="map">
                <div className="mapPath a"/>
                <div className="mapPath b"/>
                <div className="mapPath c"/>
                <div className="point one">DOOR 01</div>
                <div className="point two">DOOR 02</div>
                <div className="point three">DOOR 03</div>
                <div className="point destination">YASH SONI</div>
              </div>
              {video("walk-meeting.mp4", {onEnded:beginFuture})}
              <button className="gold" onClick={beginFuture}>CONTINUE →</button>
            </div>
          </motion.section>
        )}

        {stage === "cinema" && (
          <motion.section className="screen cinema">
            <div className="top">
              YASH SONI × DHARA
              <span>OUR IMAGINED FUTURE</span>
            </div>

            {chapter === -4 && video("hug-wide.mp4", {
              onEnded:()=>setChapter(-3)
            })}

            {chapter === -3 && video("hug-side.mp4", {
              onEnded:()=>setChapter(-2)
            })}

            {chapter === -2 && video("hug-front.mp4", {
              onEnded:()=>setChapter(-1)
            })}

            {chapter === -1 && video("hug-drone.mp4", {
              onEnded:()=>setChapter(0)
            })}

            {chapter >= 0 && chapter < scenes.length && (
              <AnimatePresence mode="wait">
                <motion.div key={chapter} className="scene"
                  initial={{opacity:0}} animate={{opacity:1}}
                  exit={{opacity:0}} transition={{duration:2}}>
                  {video(scenes[chapter][3], {loop:true})}
                  <div className="sceneText">
                    <span>{scenes[chapter][0]}</span>
                    <h1>{scenes[chapter][1]}</h1>
                    <p>{scenes[chapter][2]}</p>
                    <button className="gold" onClick={nextChapter}>
                      NEXT CHAPTER →
                    </button>
                  </div>
                </motion.div>
              </AnimatePresence>
            )}

            {chapter >= scenes.length && (
              <div className="ending">
                <h1>Our Story. Our Universe.</h1>
                <p>Made by Yash Soni for Dhara ❤️</p>
                <button className="gold" onClick={()=>setStage("intro")}>
                  REPLAY EXPERIENCE
                </button>
              </div>
            )}

            <div className="bottom">
              MADE BY YASH SONI
              <button onClick={logout}>EXIT</button>
            </div>
          </motion.section>
        )}

      </AnimatePresence>

      <footer>Made by Yash Soni for Dhara ❤️</footer>
    </div>
  );
}

const styles = `
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600&family=Montserrat:wght@300;400;500;600&display=swap');

*{box-sizing:border-box}
body{margin:0;background:#08090d;color:white;font-family:Montserrat,sans-serif}
button,input{font:inherit}
.app{min-height:100vh;overflow:hidden;background:#08090d}
.screen{min-height:100vh;position:relative;display:flex;align-items:center;justify-content:center;overflow:hidden}
.login{background:linear-gradient(#08090dcc,#08090dee),url('/images/royal-house.jpg') center/cover}
.glass{width:min(430px,90%);padding:45px 30px;text-align:center;background:#111116dd;border:1px solid #c7a66b;backdrop-filter:blur(20px)}
.logo{font:60px 'Cormorant Garamond';letter-spacing:12px;color:#e2c58c}
.glass span,.doorTitle span,.center span{font-size:10px;letter-spacing:4px;color:#dfbd79}
.glass h1,.center h1,.doorTitle h1,.routeContent h1,.sceneText h1,.ending h1{font:500 clamp(35px,6vw,70px) 'Cormorant Garamond'}
.glass p{color:#aaa;font-size:13px}
form{display:grid;gap:15px;margin-top:30px}
input{padding:16px;background:#18181f;border:1px solid #4b4540;color:white;outline:none}
.gold{background:linear-gradient(120deg,#b68a42,#f5dca0,#b68a42);border:0;padding:16px 24px;color:#16110b;letter-spacing:2px;font-weight:600;cursor:pointer}
.error{color:#ff9b9b!important}
.intro,.route,.cinema{background:#08090d}
.fullVideo{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.overlay{position:absolute;inset:0;background:linear-gradient(#08090d77,#08090ddc)}
.center,.routeContent{position:relative;z-index:2;text-align:center;padding:30px;width:100%}
.center p{color:#ccc;margin-bottom:30px}
.doors{display:block;padding:80px 5%;background:linear-gradient(#08090dcc,#08090dee),url('/images/garden-road.jpg') center/cover}
.doorTitle{text-align:center;margin-bottom:50px}
.doorGrid{display:grid;grid-template-columns:repeat(3,1fr);gap:25px;max-width:1100px;margin:auto}
.door{background:transparent;border:0;color:white;text-align:center;cursor:pointer}
.doorNum{display:block;color:#d6b477;letter-spacing:4px;margin-bottom:12px}
.doorArt{height:320px;max-width:250px;margin:auto;border:8px double #c49b56;border-radius:130px 130px 0 0;background:linear-gradient(90deg,#24190e,#78542d,#21160e);box-shadow:inset 0 0 40px #000,0 0 35px #c7a66b33;transition:.5s}
.door:hover .doorArt{transform:perspective(700px) rotateY(-10deg);box-shadow:0 0 50px #e0bb70}
.handle{margin:160px 20px 0 auto;width:12px;height:12px;border-radius:50%;background:#f1cc7c}
.door strong{display:block;margin-top:20px;font:23px 'Cormorant Garamond'}
.no{display:block;margin:50px auto;background:transparent;color:#aaa;border:1px solid #555;padding:8px 16px;font-size:10px;opacity:.5}
.map{height:260px;max-width:700px;margin:30px auto;position:relative}
.mapPath{position:absolute;width:43%;height:2px;left:28%;background:linear-gradient(90deg,transparent,#f0cc7d,transparent)}
.mapPath.a{top:30%;transform:rotate(25deg)}
.mapPath.b{top:50%}
.mapPath.c{top:70%;transform:rotate(-25deg)}
.point{position:absolute;padding:10px;background:#15151a;border:1px solid #c9a86b;font-size:10px;color:#edcc8c}
.one{top:15%;left:2%}.two{top:45%;left:2%}.three{top:75%;left:2%}
.destination{right:0;top:42%;padding:22px;border-radius:50%}
.routeContent>.fullVideo{position:relative;display:block;width:min(850px,95%);height:350px;margin:20px auto;object-fit:cover}
.cinema{width:100%;min-height:100vh}
.scene{position:absolute;inset:0;background:#08090d}
.sceneText{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;flex-direction:column;text-align:center;padding:30px;background:linear-gradient(0deg,#000c,transparent)}
.sceneText span{letter-spacing:5px;color:#e3c48b}
.sceneText p{color:#eee;line-height:1.8}
.top,.bottom{position:absolute;z-index:5;left:0;right:0;padding:22px 25px;display:flex;justify-content:space-between;font-size:10px;letter-spacing:2px;color:#e1c18a}
.top{top:0}.bottom{bottom:0}
.bottom button{background:transparent;color:white;border:1px solid #b99b63;padding:6px 12px}
.ending{position:relative;z-index:2;text-align:center}
footer{position:fixed;bottom:7px;left:0;right:0;text-align:center;color:#d9bc86;font-size:9px;letter-spacing:2px;z-index:8;pointer-events:none}
@media(max-width:700px){
.doorGrid{grid-template-columns:1fr;gap:40px}
.doorArt{height:260px;width:190px}
.doors{padding:50px 15px}
.glass{padding:35px 20px}
.top,.bottom{font-size:8px;padding:12px}
}
`;

function Root() {
  return (
    <>
      <style>{styles}</style>
      <App/>
    </>
  );
}

createRoot(document.getElementById("root")).render(<Root/>);
