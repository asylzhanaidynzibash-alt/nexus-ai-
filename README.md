import { useState, useRef, useEffect, type ReactNode } from "react";
import {
  MessageSquare, Image as ImageIcon, Clock, User,
  Settings as SettingsIcon, ChevronLeft, ChevronRight,
  ChevronDown, Send, Plus, X, Check, Zap, Crown, Shield,
  Bell, Moon, Sun, Globe, Trash2, Camera, Search, Sparkles,
  Download, Github, LogOut, Lock, HelpCircle, Info, Copy,
  ThumbsUp, ThumbsDown, MoreHorizontal, Mic, Paperclip,
  ArrowRight, RefreshCw, Bookmark, Eye, EyeOff, Star,
  Upload, Hash, AlertCircle, Share2,
} from "lucide-react";

// ─── Types ────────────────────────────────────────────────────────────────────
type Screen =
  | "welcome" | "auth" | "chat" | "models"
  | "image" | "photo" | "history"
  | "profile" | "settings" | "premium";
type ModelId = "gpt4" | "claude" | "grok";
type AuthTab = "login" | "signup";

interface Tc {
  bg: string; surface: string; surface2: string; border: string;
  text: string; text2: string; text3: string;
  accent: string; accentBg: string; accentFg: string;
  shadow: string; inputBg: string;
}

// ─── Theme ────────────────────────────────────────────────────────────────────
const LIGHT: Tc = {
  bg: "#FFFFFF", surface: "#F7F7F8", surface2: "#EEEEEF",
  border: "rgba(0,0,0,0.08)", text: "#0A0A0A", text2: "#6B6B6B",
  text3: "#B4B4B4", accent: "#6366F1", accentBg: "#EEF2FF",
  accentFg: "#FFFFFF", shadow: "0 1px 4px rgba(0,0,0,0.07)",
  inputBg: "#F3F3F5",
};
const DARK: Tc = {
  bg: "#0F0F11", surface: "#1C1C21", surface2: "#252530",
  border: "rgba(255,255,255,0.07)", text: "#F0F0F5", text2: "#9090A0",
  text3: "#4A4A5A", accent: "#818CF8", accentBg: "#1E1B4B",
  accentFg: "#FFFFFF", shadow: "0 1px 6px rgba(0,0,0,0.5)",
  inputBg: "#242430",
};
const getT = (dark: boolean): Tc => dark ? DARK : LIGHT;

// ─── Models ───────────────────────────────────────────────────────────────────
const MODELS = [
  {
    id: "gpt4" as ModelId, name: "ChatGPT", company: "OpenAI",
    version: "GPT-4o", color: "#10A37F", initial: "G",
    lightBg: "#ECFDF5", darkBg: "#022C22",
    caps: ["Reasoning", "Coding", "Math", "Vision"],
    desc: "Most capable for reasoning, coding, and complex tasks. Excels at structured problem-solving.",
  },
  {
    id: "claude" as ModelId, name: "Claude", company: "Anthropic",
    version: "Sonnet 3.7", color: "#D97706", initial: "C",
    lightBg: "#FFFBEB", darkBg: "#27180A",
    caps: ["Writing", "Analysis", "Long context", "Safety"],
    desc: "Best for nuanced writing, analysis, and deep reasoning with exceptional long-context handling.",
  },
  {
    id: "grok" as ModelId, name: "Grok", company: "xAI",
    version: "Grok 2.0", color: "#E11D48", initial: "×",
    lightBg: "#FFF1F2", darkBg: "#2D0A0F",
    caps: ["Web search", "Real-time", "Creative", "Images"],
    desc: "Real-time web access with witty personality. Ideal for current events and creative tasks.",
  },
];

// ─── Data ─────────────────────────────────────────────────────────────────────
const MESSAGES_INIT = [
  { role: "user", content: "Explain quantum entanglement in simple terms" },
  {
    role: "ai",
    content: "Quantum entanglement is when two particles become linked so that measuring one instantly determines the state of the other — regardless of the distance between them.\n\nImagine two coins: flip one and get heads, and the other *always* shows tails, even if it's on the other side of the galaxy. The information transfers instantaneously — faster than light.",
  },
  { role: "user", content: "Can you show me a Python example?" },
  {
    role: "ai",
    content: "Here's a simplified simulation of entangled particle states:",
    code: "import random\n\ndef entangled_pair():\n    # Both particles share quantum state\n    spin = random.choice([0, 1])\n    return spin, 1 - spin  # Always opposite\n\na, b = entangled_pair()\nprint(f'Particle A: {a}')  # 0 or 1\nprint(f'Particle B: {b}')  # Always opposite of A",
  },
];

const HISTORY_ITEMS = [
  { id: 1, model: "gpt4" as ModelId, title: "Quantum entanglement explained", preview: "The particles are always correlated...", date: "Just now", pinned: true },
  { id: 2, model: "claude" as ModelId, title: "Marketing copy for product launch", preview: "Here's a compelling headline for...", date: "2h ago" },
  { id: 3, model: "grok" as ModelId, title: "Latest AI news roundup", preview: "Based on today's web search results...", date: "Yesterday" },
  { id: 4, model: "gpt4" as ModelId, title: "React component architecture", preview: "For your use case, I'd recommend...", date: "2 days ago" },
  { id: 5, model: "claude" as ModelId, title: "Essay on climate policy", preview: "The intersection of economic incentives...", date: "3 days ago" },
  { id: 6, model: "grok" as ModelId, title: "Market sentiment analysis", preview: "Looking at real-time data, Bitcoin...", date: "1 week ago" },
];

const IMAGE_STYLES = ["Photorealistic", "Digital Art", "Anime", "Oil Painting", "Watercolor", "3D Render", "Cinematic"];

const SETTINGS_DATA = [
  {
    section: "Appearance",
    items: [
      { icon: Moon, label: "Dark Mode", type: "toggle", key: "darkMode" },
      { icon: Globe, label: "Language", type: "select", value: "English" },
      { icon: Hash, label: "Font Size", type: "select", value: "Medium" },
    ],
  },
  {
    section: "AI & Chat",
    items: [
      { icon: Zap, label: "Streaming responses", type: "toggle", key: "streaming", defaultOn: true },
      { icon: Copy, label: "Auto-copy code blocks", type: "toggle", key: "autoCopy" },
      { icon: Bookmark, label: "Save all conversations", type: "toggle", key: "saveChats", defaultOn: true },
    ],
  },
  {
    section: "Notifications",
    items: [
      { icon: Bell, label: "Push notifications", type: "toggle", key: "push", defaultOn: true },
      { icon: Bell, label: "Email digest", type: "toggle", key: "email" },
    ],
  },
  {
    section: "Privacy & Data",
    items: [
      { icon: Shield, label: "Help improve AI training", type: "toggle", key: "training" },
      { icon: Lock, label: "App passcode", type: "arrow" },
      { icon: Trash2, label: "Clear all history", type: "danger" },
    ],
  },
  {
    section: "Account",
    items: [
      { icon: Crown, label: "Upgrade to Premium", type: "premium" },
      { icon: HelpCircle, label: "Help & Support", type: "arrow" },
      { icon: Info, label: "About NexusAI", type: "arrow" },
      { icon: LogOut, label: "Sign Out", type: "danger" },
    ],
  },
];

const GEN_GRADIENTS = [
  "linear-gradient(135deg, #667EEA 0%, #764BA2 100%)",
  "linear-gradient(135deg, #F093FB 0%, #F5576C 100%)",
  "linear-gradient(135deg, #4FACFE 0%, #00F2FE 100%)",
  "linear-gradient(135deg, #43E97B 0%, #38F9D7 100%)",
];

// ─── Global CSS ───────────────────────────────────────────────────────────────
const CSS = `
  @keyframes bounce-dot {
    0%, 60%, 100% { transform: translateY(0); opacity: 0.35; }
    30% { transform: translateY(-5px); opacity: 1; }
  }
  @keyframes slide-up {
    from { opacity: 0; transform: translateY(16px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fade-in {
    from { opacity: 0; }
    to { opacity: 1; }
  }
  @keyframes sheet-up {
    from { transform: translateY(100%); }
    to { transform: translateY(0); }
  }
  .dot-1 { animation: bounce-dot 1.4s ease infinite; }
  .dot-2 { animation: bounce-dot 1.4s ease infinite 0.2s; }
  .dot-3 { animation: bounce-dot 1.4s ease infinite 0.4s; }
  .slide-up { animation: slide-up 0.3s ease forwards; }
  .fade-in { animation: fade-in 0.25s ease forwards; }
  .sheet-up { animation: sheet-up 0.35s cubic-bezier(0.32,0.72,0,1) forwards; }
  .hide-scroll { scrollbar-width: none; -ms-overflow-style: none; }
  .hide-scroll::-webkit-scrollbar { display: none; }
`;

// ─── Tiny shared components ────────────────────────────────────────────────────
function ModelAvatar({ id, size = 32 }: { id: ModelId; size?: number }) {
  const m = MODELS.find(m => m.id === id)!;
  return (
    <div className="flex items-center justify-center rounded-xl font-bold shrink-0"
         style={{ width: size, height: size, background: m.color, color: "#fff", fontSize: size * 0.38 }}>
      {m.initial}
    </div>
  );
}

function ModelPill({ id, dark }: { id: ModelId; dark: boolean }) {
  const m = MODELS.find(m => m.id === id)!;
  const t = getT(dark);
  return (
    <span className="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-full text-[11px] font-semibold"
          style={{ background: t.surface2, color: t.text2 }}>
      <span className="w-1.5 h-1.5 rounded-full shrink-0" style={{ background: m.color }} />
      {m.name}
    </span>
  );
}

function Chip({ label, active, color, onClick }: { label: string; active?: boolean; color?: string; onClick?: () => void }) {
  return (
    <button
      onClick={onClick}
      className="shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold transition-all active:scale-95"
      style={{
        background: active ? (color || "#6366F1") : "rgba(127,127,127,0.1)",
        color: active ? "#fff" : "rgba(127,127,127,0.8)",
        border: active ? "none" : "1px solid rgba(127,127,127,0.15)",
      }}
    >
      {label}
    </button>
  );
}

function Sw({ on, toggle }: { on: boolean; toggle: () => void }) {
  return (
    <button onClick={toggle}
            className="relative rounded-full transition-all duration-300 shrink-0"
            style={{ width: 44, height: 26, background: on ? "#6366F1" : "rgba(120,120,130,0.3)" }}>
      <div className="absolute top-[3px] rounded-full bg-white shadow-sm transition-all duration-300"
           style={{ width: 20, height: 20, left: on ? 21 : 3 }} />
    </button>
  );
}

function ScreenHeader({ title, onBack, dark, right }: { title: string; onBack?: () => void; dark: boolean; right?: ReactNode }) {
  const t = getT(dark);
  return (
    <div className="flex items-center justify-between px-5 py-4 shrink-0"
         style={{ borderBottom: `1px solid ${t.border}` }}>
      <div className="flex items-center gap-3">
        {onBack && (
          <button onClick={onBack}
                  className="w-8 h-8 rounded-xl flex items-center justify-center active:scale-95 transition-transform"
                  style={{ background: t.surface }}>
            <ChevronLeft className="w-4 h-4" style={{ color: t.text }} />
          </button>
        )}
        <span className="text-[17px] font-semibold" style={{ color: t.text }}>{title}</span>
      </div>
      {right}
    </div>
  );
}

function StatusBar({ dark }: { dark: boolean }) {
  const t = getT(dark);
  return (
    <div className="flex items-center justify-between shrink-0" style={{ height: 44, paddingLeft: 20, paddingRight: 16, paddingTop: 12 }}>
      <span className="text-[13px] font-semibold" style={{ color: t.text }}>9:41</span>
      <div className="flex items-center gap-1.5">
        {/* Signal */}
        <div className="flex items-end gap-px">
          {[3, 5, 7, 9].map((h, i) => (
            <div key={i} className="w-[3px] rounded-[1px]" style={{ height: h, background: i < 3 ? t.text : t.text3 }} />
          ))}
        </div>
        {/* WiFi symbol */}
        <svg width="16" height="12" viewBox="0 0 16 12" fill="none">
          <path d="M8 10.5a1.5 1.5 0 100-3 1.5 1.5 0 000 3z" fill={t.text as string} />
          <path d="M4.7 7.2A4.7 4.7 0 018 5.8a4.7 4.7 0 013.3 1.4" stroke={t.text as string} strokeWidth="1.5" strokeLinecap="round" fill="none" />
          <path d="M2 4.5A8 8 0 018 2a8 8 0 016 2.5" stroke={t.text3 as string} strokeWidth="1.5" strokeLinecap="round" fill="none" />
        </svg>
        {/* Battery */}
        <div className="flex items-center gap-0.5">
          <div className="rounded-[3px] border flex items-center pl-px" style={{ width: 22, height: 12, borderColor: t.text }}>
            <div className="rounded-[1px] h-[8px]" style={{ width: 15, background: t.text }} />
          </div>
          <div className="rounded-[1px]" style={{ width: 1.5, height: 5, background: t.text }} />
        </div>
      </div>
    </div>
  );
}

function DynamicIsland() {
  return (
    <div className="absolute top-3 left-1/2 -translate-x-1/2 z-20"
         style={{ width: 120, height: 34, background: "#000", borderRadius: 20 }} />
  );
}

// ─── Screen: Welcome ──────────────────────────────────────────────────────────
function WelcomeScreen({ dark, navigate }: { dark: boolean; navigate: (s: Screen) => void }) {
  const t = getT(dark);
  return (
    <div className="flex flex-col h-full px-7 pb-10 slide-up" style={{ background: t.bg }}>
      <div className="flex-1 flex flex-col items-center justify-center gap-0 text-center">
        {/* Logo */}
        <div className="w-20 h-20 rounded-[28px] flex items-center justify-center mb-7 shadow-xl"
             style={{ background: "linear-gradient(145deg, #6366F1 0%, #8B5CF6 50%, #EC4899 100%)" }}>
          <Sparkles className="w-9 h-9 text-white" />
        </div>

        <h1 className="text-[32px] font-bold tracking-tight mb-2" style={{ color: t.text, lineHeight: 1.15 }}>
          NexusAI
        </h1>
        <p className="text-base mb-10 max-w-[240px] leading-relaxed" style={{ color: t.text2 }}>
          All your AI models.<br />One beautiful experience.
        </p>

        {/* Model previews */}
        <div className="flex items-center gap-2 mb-12">
          {MODELS.map(m => (
            <div key={m.id} className="flex items-center gap-2 px-3 py-2 rounded-xl"
                 style={{ background: dark ? m.darkBg : m.lightBg }}>
              <div className="w-6 h-6 rounded-lg flex items-center justify-center text-[11px] font-bold text-white"
                   style={{ background: m.color }}>
                {m.initial}
              </div>
              <span className="text-xs font-semibold" style={{ color: m.color }}>{m.name}</span>
            </div>
          ))}
        </div>
      </div>

      {/* CTAs */}
      <div className="flex flex-col gap-3">
        <button
          onClick={() => navigate("auth")}
          className="w-full py-4 rounded-2xl text-[15px] font-semibold text-white active:scale-[0.98] transition-transform"
          style={{ background: "linear-gradient(135deg, #6366F1, #8B5CF6)" }}>
          Get Started
        </button>
        <button
          onClick={() => navigate("auth")}
          className="w-full py-4 rounded-2xl text-[15px] font-semibold active:scale-[0.98] transition-transform"
          style={{ color: t.accent, background: t.surface }}>
          I already have an account
        </button>
        <p className="text-center text-[11px] mt-1 leading-relaxed" style={{ color: t.text3 }}>
          By continuing, you agree to our{" "}
          <span style={{ color: t.accent }}>Terms of Service</span> and{" "}
          <span style={{ color: t.accent }}>Privacy Policy</span>
        </p>
      </div>
    </div>
  );
}

// ─── Screen: Auth ─────────────────────────────────────────────────────────────
function AuthScreen({ dark, navigate }: { dark: boolean; navigate: (s: Screen) => void }) {
  const t = getT(dark);
  const [tab, setTab] = useState<AuthTab>("login");
  const [email, setEmail] = useState("");
  const [pw, setPw] = useState("");
  const [showPw, setShowPw] = useState(false);
  const [name, setName] = useState("");

  const inputStyle: { [key: string]: string | number } = {
    background: t.inputBg, border: `1px solid ${t.border}`,
    color: t.text, borderRadius: 14, padding: "13px 16px",
    fontSize: 15, outline: "none", width: "100%",
  };

  return (
    <div className="flex flex-col h-full px-6 pb-8 overflow-y-auto hide-scroll slide-up" style={{ background: t.bg }}>
      <div className="pt-6 pb-5 flex justify-center">
        <div className="w-12 h-12 rounded-2xl flex items-center justify-center"
             style={{ background: "linear-gradient(145deg, #6366F1, #8B5CF6)" }}>
          <Sparkles className="w-6 h-6 text-white" />
        </div>
      </div>

      {/* Tabs */}
      <div className="flex gap-1 p-1 rounded-2xl mb-7" style={{ background: t.surface }}>
        {(["login", "signup"] as AuthTab[]).map(tabId => (
          <button key={tabId} onClick={() => setTab(tabId)}
                  className="flex-1 py-2.5 rounded-xl text-[14px] font-semibold transition-all"
                  style={{
                    background: tab === tabId ? t.bg : "transparent",
                    color: tab === tabId ? t.text : t.text2,
                    boxShadow: tab === tabId ? t.shadow : "none",
                  }}>
            {tabId === "login" ? "Sign In" : "Sign Up"}
          </button>
        ))}
      </div>

      <div className="flex flex-col gap-3">
        {tab === "signup" && (
          <input style={inputStyle} placeholder="Full name" value={name}
                 onChange={e => setName(e.target.value)} />
        )}
        <input style={inputStyle} placeholder="Email address" type="email"
               value={email} onChange={e => setEmail(e.target.value)} />
        <div className="relative">
          <input style={{ ...inputStyle, paddingRight: 48 }}
                 placeholder="Password" type={showPw ? "text" : "password"}
                 value={pw} onChange={e => setPw(e.target.value)} />
          <button onClick={() => setShowPw(!showPw)}
                  className="absolute right-4 top-1/2 -translate-y-1/2"
                  style={{ color: t.text3 }}>
            {showPw ? <EyeOff className="w-4 h-4" /> : <Eye className="w-4 h-4" />}
          </button>
        </div>
        {tab === "login" && (
          <button className="self-end text-[13px] font-medium" style={{ color: t.accent }}>
            Forgot password?
          </button>
        )}

        <button
          onClick={() => navigate("chat")}
          className="w-full py-4 rounded-2xl text-[15px] font-semibold text-white mt-1 active:scale-[0.98] transition-transform"
          style={{ background: "linear-gradient(135deg, #6366F1, #8B5CF6)" }}>
          {tab === "login" ? "Sign In" : "Create Account"}
        </button>
      </div>

      {/* Divider */}
      <div className="flex items-center gap-3 my-6">
        <div className="flex-1 h-px" style={{ background: t.border }} />
        <span className="text-[12px]" style={{ color: t.text3 }}>or continue with</span>
        <div className="flex-1 h-px" style={{ background: t.border }} />
      </div>

      {/* Social */}
      <div className="flex flex-col gap-3">
        {[
          { label: "Google", icon: "G", bg: "#DB4437", cb: () => navigate("chat") },
          { label: "Apple", icon: "", bg: "#000", cb: () => navigate("chat") },
          { label: "GitHub", icon: null, bg: "#24292F", cb: () => navigate("chat") },
        ].map(s => (
          <button key={s.label} onClick={s.cb}
                  className="flex items-center justify-center gap-3 py-3.5 rounded-2xl text-[14px] font-semibold active:scale-[0.98] transition-transform"
                  style={{ background: t.surface, border: `1px solid ${t.border}`, color: t.text }}>
            {s.icon === null
              ? <Github className="w-4 h-4" />
              : <span className="text-[14px] font-black" style={{ color: s.bg }}>{s.icon || "⌘"}</span>
            }
            Continue with {s.label}
          </button>
        ))}
      </div>
    </div>
  );
}

// ─── Screen: Chat ─────────────────────────────────────────────────────────────
function ChatScreen({
  dark, navigate, model, setModel,
}: {
  dark: boolean; navigate: (s: Screen) => void;
  model: ModelId; setModel: (m: ModelId) => void;
}) {
  const t = getT(dark);
  const m = MODELS.find(m => m.id === model)!;
  const [messages, setMessages] = useState(MESSAGES_INIT);
  const [input, setInput] = useState("");
  const [typing, setTyping] = useState(false);
  const scrollRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (scrollRef.current) {
      scrollRef.current.scrollTop = scrollRef.current.scrollHeight;
    }
  }, [messages, typing]);

  const send = () => {
    if (!input.trim()) return;
    const text = input;
    setInput("");
    setMessages(prev => [...prev, { role: "user", content: text }]);
    setTyping(true);
    setTimeout(() => {
      setTyping(false);
      setMessages(prev => [...prev, {
        role: "ai",
        content: "That's a great question. Based on my analysis, I'd approach this by first breaking down the core components, then systematically addressing each one. Let me walk you through my thinking...",
      }]);
    }, 2200);
  };

  return (
    <div className="flex flex-col h-full" style={{ background: t.bg }}>
      {/* Header */}
      <div className="flex items-center justify-between px-4 py-3 shrink-0"
           style={{ borderBottom: `1px solid ${t.border}` }}>
        <button onClick={() => navigate("history")}
                className="w-9 h-9 flex items-center justify-center rounded-xl active:scale-95 transition-transform"
                style={{ background: t.surface }}>
          <Clock className="w-4 h-4" style={{ color: t.text2 }} />
        </button>

        <button onClick={() => navigate("models")}
                className="flex items-center gap-2 px-3 py-1.5 rounded-xl active:scale-95 transition-transform"
                style={{ background: t.surface }}>
          <ModelAvatar id={model} size={22} />
          <span className="text-[14px] font-semibold" style={{ color: t.text }}>{m.name}</span>
          <ChevronDown className="w-3.5 h-3.5" style={{ color: t.text3 }} />
        </button>

        <button className="w-9 h-9 flex items-center justify-center rounded-xl active:scale-95 transition-transform"
                style={{ background: t.surface }}>
          <Plus className="w-4 h-4" style={{ color: t.text2 }} />
        </button>
      </div>

      {/* Messages */}
      <div ref={scrollRef} className="flex-1 overflow-y-auto hide-scroll px-4 py-4 flex flex-col gap-4">
        {messages.map((msg, i) => (
          <div key={i} className={`flex ${msg.role === "user" ? "justify-end" : "justify-start"} gap-2 slide-up`}>
            {msg.role === "ai" && <ModelAvatar id={model} size={28} />}
            <div className="max-w-[82%]">
              <div className="rounded-2xl px-4 py-3 text-[14px] leading-relaxed"
                   style={{
                     background: msg.role === "user" ? m.color : t.surface,
                     color: msg.role === "user" ? "#fff" : t.text,
                     borderBottomRightRadius: msg.role === "user" ? 6 : undefined,
                     borderBottomLeftRadius: msg.role === "ai" ? 6 : undefined,
                   }}>
                {msg.content}
                {(msg as any).code && (
                  <div className="mt-3 rounded-xl overflow-hidden"
                       style={{ background: dark ? "#0A0A0D" : "#1A1A2E" }}>
                    <div className="flex items-center justify-between px-3 py-2"
                         style={{ borderBottom: "1px solid rgba(255,255,255,0.07)" }}>
                      <span className="text-[11px] font-mono text-emerald-400">python</span>
                      <button className="flex items-center gap-1 text-[11px]" style={{ color: "rgba(255,255,255,0.4)" }}>
                        <Copy className="w-3 h-3" /> Copy
                      </button>
                    </div>
                    <pre className="text-[12px] p-3 overflow-x-auto hide-scroll leading-relaxed"
                         style={{ color: "#7DD3FC", fontFamily: "'JetBrains Mono', monospace" }}>
                      {(msg as any).code}
                    </pre>
                  </div>
                )}
              </div>
              {msg.role === "ai" && (
                <div className="flex gap-2 mt-1.5 pl-1">
                  {[ThumbsUp, ThumbsDown, Copy, RefreshCw].map((Icon, j) => (
                    <button key={j} className="w-6 h-6 flex items-center justify-center rounded-lg active:scale-90 transition-transform">
                      <Icon className="w-3 h-3" style={{ color: t.text3 }} />
                    </button>
                  ))}
                </div>
              )}
            </div>
          </div>
        ))}

        {typing && (
          <div className="flex items-start gap-2">
            <ModelAvatar id={model} size={28} />
            <div className="flex items-center gap-1.5 rounded-2xl px-4 py-3.5"
                 style={{ background: t.surface, borderBottomLeftRadius: 6 }}>
              <div className="w-2 h-2 rounded-full dot-1" style={{ background: t.text3 }} />
              <div className="w-2 h-2 rounded-full dot-2" style={{ background: t.text3 }} />
              <div className="w-2 h-2 rounded-full dot-3" style={{ background: t.text3 }} />
            </div>
          </div>
        )}
      </div>

      {/* Input bar */}
      <div className="px-4 py-3 shrink-0" style={{ borderTop: `1px solid ${t.border}` }}>
        <div className="flex items-end gap-2">
          <button className="w-9 h-9 shrink-0 rounded-xl flex items-center justify-center active:scale-95"
                  style={{ background: t.surface }}>
            <Paperclip className="w-4 h-4" style={{ color: t.text2 }} />
          </button>
          <div className="flex-1 rounded-2xl flex items-end gap-2 px-3 py-2.5"
               style={{ background: t.surface, border: `1px solid ${t.border}` }}>
            <textarea
              rows={1}
              className="flex-1 bg-transparent text-[14px] resize-none outline-none hide-scroll"
              style={{ color: t.text, maxHeight: 88, lineHeight: "1.5" }}
              placeholder="Message NexusAI…"
              value={input}
              onChange={e => setInput(e.target.value)}
              onKeyDown={e => { if (e.key === "Enter" && !e.shiftKey) { e.preventDefault(); send(); } }}
            />
            <button className="w-7 h-7 rounded-lg flex items-center justify-center shrink-0">
              <Mic className="w-4 h-4" style={{ color: t.text3 }} />
            </button>
          </div>
          <button
            onClick={send}
            className="w-9 h-9 shrink-0 rounded-xl flex items-center justify-center active:scale-95 transition-transform"
            style={{ background: input.trim() ? m.color : t.surface }}>
            <Send className="w-4 h-4" style={{ color: input.trim() ? "#fff" : t.text3 }} />
          </button>
        </div>
      </div>
    </div>
  );
}

// ─── Screen: Model Select ─────────────────────────────────────────────────────
function ModelSelectScreen({
  dark, navigate, model, setModel,
}: {
  dark: boolean; navigate: (s: Screen) => void;
  model: ModelId; setModel: (m: ModelId) => void;
}) {
  const t = getT(dark);
  return (
    <div className="flex flex-col h-full" style={{ background: t.bg }}>
      <ScreenHeader title="Choose AI Model" onBack={() => navigate("chat")} dark={dark} />
      <div className="flex-1 overflow-y-auto hide-scroll px-5 py-5 flex flex-col gap-4">
        {MODELS.map(m => {
          const active = model === m.id;
          return (
            <button
              key={m.id}
              onClick={() => { setModel(m.id); navigate("chat"); }}
              className="w-full rounded-2xl p-5 text-left active:scale-[0.98] transition-all slide-up"
              style={{
                background: active ? (dark ? m.darkBg : m.lightBg) : t.surface,
                border: `2px solid ${active ? m.color : t.border}`,
              }}>
              <div className="flex items-start justify-between mb-4">
                <div className="flex items-center gap-3">
                  <div className="w-12 h-12 rounded-2xl flex items-center justify-center text-xl font-black text-white"
                       style={{ background: m.color }}>{m.initial}</div>
                  <div>
                    <div className="text-[16px] font-bold" style={{ color: t.text }}>{m.name}</div>
                    <div className="text-[12px] font-medium" style={{ color: t.text2 }}>{m.company} · {m.version}</div>
                  </div>
                </div>
                {active && (
                  <div className="w-6 h-6 rounded-full flex items-center justify-center"
                       style={{ background: m.color }}>
                    <Check className="w-3.5 h-3.5 text-white" />
                  </div>
                )}
              </div>
              <p className="text-[13px] leading-relaxed mb-4" style={{ color: t.text2 }}>{m.desc}</p>
              <div className="flex flex-wrap gap-2">
                {m.caps.map(cap => (
                  <span key={cap} className="text-[11px] font-semibold px-2.5 py-1 rounded-lg"
                        style={{ background: active ? `${m.color}22` : t.surface2, color: active ? m.color : t.text3 }}>
                    {cap}
                  </span>
                ))}
              </div>
            </button>
          );
        })}

        {/* Coming soon */}
        <div className="rounded-2xl p-5" style={{ background: t.surface, border: `1px dashed ${t.border}` }}>
          <div className="flex items-center gap-2 mb-3">
            <Sparkles className="w-4 h-4" style={{ color: t.text3 }} />
            <span className="text-[12px] font-bold uppercase tracking-widest" style={{ color: t.text3 }}>Coming Soon</span>
          </div>
          <div className="flex gap-3">
            {["Gemini Ultra", "Llama 3.1", "Mistral Large"].map(name => (
              <span key={name} className="text-[12px] font-medium px-3 py-1.5 rounded-xl"
                    style={{ background: t.surface2, color: t.text3 }}>
                {name}
              </span>
            ))}
          </div>
        </div>
      </div>
    </div>
  );
}

// ─── Screen: Image Generation ─────────────────────────────────────────────────
function ImageGenScreen({ dark, navigate }: { dark: boolean; navigate: (s: Screen) => void }) {
  const t = getT(dark);
  const [prompt, setPrompt] = useState("");
  const [style, setStyle] = useState("Photorealistic");
  const [ratio, setRatio] = useState("1:1");
  const [generated, setGenerated] = useState(false);
  const [loading, setLoading] = useState(false);

  const generate = () => {
    setLoading(true);
    setTimeout(() => { setLoading(false); setGenerated(true); }, 2000);
  };

  return (
    <div className="flex flex-col h-full" style={{ background: t.bg }}>
      <ScreenHeader title="Image Generation" onBack={() => navigate("chat")} dark={dark}
        right={
          <div className="w-8 h-8 rounded-xl flex items-center justify-center" style={{ background: t.surface }}>
            <Sparkles className="w-4 h-4" style={{ color: t.accent }} />
          </div>
        } />

      <div className="flex-1 overflow-y-auto hide-scroll px-5 py-5 flex flex-col gap-5">
        {/* Prompt */}
        <div className="rounded-2xl p-4 flex flex-col gap-3" style={{ background: t.surface, border: `1px solid ${t.border}` }}>
          <textarea
            rows={3}
            className="bg-transparent text-[14px] resize-none outline-none hide-scroll"
            style={{ color: t.text, lineHeight: 1.6 }}
            placeholder="A futuristic city at golden hour, reflected in water, cinematic lighting..."
            value={prompt}
            onChange={e => setPrompt(e.target.value)}
          />
          <div className="flex items-center justify-between">
            <span className="text-[11px]" style={{ color: t.text3 }}>{prompt.length}/500</span>
            <button
              onClick={generate}
              disabled={loading}
              className="flex items-center gap-2 px-4 py-2 rounded-xl text-[13px] font-semibold text-white active:scale-95 transition-transform"
              style={{ background: loading ? t.text3 : "linear-gradient(135deg, #6366F1, #8B5CF6)" }}>
              {loading
                ? <><div className="w-3 h-3 border-2 border-white/30 border-t-white rounded-full animate-spin" /> Generating...</>
                : <><Sparkles className="w-3.5 h-3.5" /> Generate</>
              }
            </button>
          </div>
        </div>

        {/* Styles */}
        <div>
          <p className="text-[12px] font-semibold uppercase tracking-wider mb-3" style={{ color: t.text3 }}>Style</p>
          <div className="flex gap-2 overflow-x-auto hide-scroll pb-1">
            {IMAGE_STYLES.map(s => (
              <Chip key={s} label={s} active={style === s} onClick={() => setStyle(s)} />
            ))}
          </div>
        </div>

        {/* Ratio */}
        <div>
          <p className="text-[12px] font-semibold uppercase tracking-wider mb-3" style={{ color: t.text3 }}>Aspect Ratio</p>
          <div className="flex gap-2">
            {["1:1", "16:9", "9:16", "4:3"].map(r => (
              <button key={r} onClick={() => setRatio(r)}
                      className="px-4 py-2 rounded-xl text-[13px] font-semibold transition-all"
                      style={{
                        background: ratio === r ? t.accent : t.surface,
                        color: ratio === r ? "#fff" : t.text2,
                      }}>
                {r}
              </button>
            ))}
          </div>
        </div>

        {/* Results */}
        {generated && (
          <div className="slide-up">
            <div className="flex items-center justify-between mb-3">
              <p className="text-[12px] font-semibold uppercase tracking-wider" style={{ color: t.text3 }}>Generated</p>
              <div className="flex gap-2">
                <button className="flex items-center gap-1.5 text-[12px] font-medium active:scale-95"
                        style={{ color: t.accent }}>
                  <RefreshCw className="w-3.5 h-3.5" /> Regenerate
                </button>
              </div>
            </div>
            <div className="grid grid-cols-2 gap-3">
              {GEN_GRADIENTS.map((grad, i) => (
                <div key={i} className="aspect-square rounded-2xl relative overflow-hidden group"
                     style={{ background: grad }}>
                  <div className="absolute inset-0 flex items-end p-2 opacity-0 group-hover:opacity-100 transition-opacity"
                       style={{ background: "linear-gradient(to top, rgba(0,0,0,0.6) 0%, transparent 60%)" }}>
                    <button className="ml-auto w-7 h-7 rounded-xl bg-white/20 flex items-center justify-center">
                      <Download className="w-3.5 h-3.5 text-white" />
                    </button>
                  </div>
                </div>
              ))}
            </div>
          </div>
        )}

        {!generated && !loading && (
          <div className="flex-1 flex flex-col items-center justify-center py-10 gap-3">
            <div className="w-16 h-16 rounded-2xl flex items-center justify-center"
                 style={{ background: t.surface }}>
              <ImageIcon className="w-7 h-7" style={{ color: t.text3 }} />
            </div>
            <p className="text-[13px] text-center" style={{ color: t.text3 }}>
              Enter a prompt to generate images
            </p>
          </div>
        )}
      </div>
    </div>
  );
}

// ─── Screen: Photo Analysis ───────────────────────────────────────────────────
function PhotoScreen({ dark, navigate }: { dark: boolean; navigate: (s: Screen) => void }) {
  const t = getT(dark);
  const [uploaded, setUploaded] = useState(false);
  const [query, setQuery] = useState("");
  const [analyzed, setAnalyzed] = useState(false);
  const [loading, setLoading] = useState(false);

  const analyze = () => {
    if (!uploaded) { setUploaded(true); return; }
    setLoading(true);
    setTimeout(() => { setLoading(false); setAnalyzed(true); }, 1800);
  };

  return (
    <div className="flex flex-col h-full" style={{ background: t.bg }}>
      <ScreenHeader title="Photo Analysis" onBack={() => navigate("chat")} dark={dark} />
      <div className="flex-1 overflow-y-auto hide-scroll px-5 py-5 flex flex-col gap-5">

        {/* Upload zone */}
        {!uploaded ? (
          <button
            onClick={() => setUploaded(true)}
            className="w-full rounded-3xl flex flex-col items-center justify-center gap-4 py-14 active:scale-[0.99] transition-transform"
            style={{ background: t.surface, border: `2px dashed ${t.border}` }}>
            <div className="w-14 h-14 rounded-2xl flex items-center justify-center"
                 style={{ background: t.accentBg }}>
              <Camera className="w-7 h-7" style={{ color: t.accent }} />
            </div>
            <div className="text-center">
              <p className="text-[15px] font-semibold mb-1" style={{ color: t.text }}>Upload a photo</p>
              <p className="text-[13px]" style={{ color: t.text3 }}>Tap to choose from library or camera</p>
            </div>
            <div className="flex gap-3">
              {["Camera", "Library", "Files"].map(src => (
                <span key={src} className="text-[12px] font-semibold px-3 py-1.5 rounded-xl"
                      style={{ background: t.surface2, color: t.text2 }}>{src}</span>
              ))}
            </div>
          </button>
        ) : (
          <div className="rounded-3xl overflow-hidden relative">
            <img
              src="https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=390&h=260&fit=crop&auto=format"
              alt="Uploaded photo — mountain landscape"
              className="w-full object-cover"
              style={{ height: 220 }}
            />
            <button
              onClick={() => { setUploaded(false); setAnalyzed(false); setQuery(""); }}
              className="absolute top-3 right-3 w-8 h-8 rounded-xl bg-black/50 flex items-center justify-center">
              <X className="w-4 h-4 text-white" />
            </button>
            {analyzed && (
              <div className="absolute bottom-3 left-3">
                <span className="text-[11px] font-semibold px-2.5 py-1 rounded-full bg-emerald-500 text-white">
                  ✓ Analyzed
                </span>
              </div>
            )}
          </div>
        )}

        {/* Query */}
        {uploaded && (
          <div className="slide-up">
            <div className="rounded-2xl px-4 py-3 flex gap-3 items-end"
                 style={{ background: t.surface, border: `1px solid ${t.border}` }}>
              <textarea
                rows={2}
                className="flex-1 bg-transparent text-[14px] resize-none outline-none hide-scroll"
                style={{ color: t.text, lineHeight: 1.6 }}
                placeholder="What would you like to know about this photo?"
                value={query}
                onChange={e => setQuery(e.target.value)}
              />
              <button
                onClick={analyze}
                disabled={loading}
                className="shrink-0 w-9 h-9 rounded-xl flex items-center justify-center active:scale-95 transition-transform"
                style={{ background: t.accent }}>
                {loading
                  ? <div className="w-4 h-4 border-2 border-white/30 border-t-white rounded-full animate-spin" />
                  : <Send className="w-4 h-4 text-white" />
                }
              </button>
            </div>
          </div>
        )}

        {/* Analysis result */}
        {analyzed && (
          <div className="rounded-2xl p-5 slide-up" style={{ background: t.surface, border: `1px solid ${t.border}` }}>
            <div className="flex items-center gap-2 mb-4">
              <ModelAvatar id="gpt4" size={26} />
              <span className="text-[13px] font-semibold" style={{ color: t.text2 }}>Vision Analysis</span>
            </div>
            <p className="text-[14px] leading-relaxed mb-4" style={{ color: t.text }}>
              This is a stunning mountain landscape photograph, likely taken in the Swiss Alps or similar alpine region. The image captures dramatic rocky peaks with snow coverage at higher elevations.
            </p>
            <div className="flex flex-col gap-2">
              {[
                { label: "Scene", value: "Alpine mountain landscape" },
                { label: "Time of day", value: "Late afternoon / golden hour" },
                { label: "Weather", value: "Clear skies, excellent visibility" },
                { label: "Subject", value: "Rocky peaks, snow coverage" },
              ].map(item => (
                <div key={item.label} className="flex items-center justify-between py-2"
                     style={{ borderBottom: `1px solid ${t.border}` }}>
                  <span className="text-[13px]" style={{ color: t.text3 }}>{item.label}</span>
                  <span className="text-[13px] font-medium" style={{ color: t.text }}>{item.value}</span>
                </div>
              ))}
            </div>
          </div>
        )}
      </div>
    </div>
  );
}

// ─── Screen: History ──────────────────────────────────────────────────────────
function HistoryScreen({ dark, navigate }: { dark: boolean; navigate: (s: Screen) => void }) {
  const t = getT(dark);
  const [filter, setFilter] = useState<string>("All");
  const [query, setQuery] = useState("");
  const filters = ["All", "ChatGPT", "Claude", "Grok"];

  const filtered = HISTORY_ITEMS.filter(item => {
    const modelMatch = filter === "All" || MODELS.find(m => m.id === item.model)?.name === filter;
    const textMatch = !query || item.title.toLowerCase().includes(query.toLowerCase());
    return modelMatch && textMatch;
  });

  return (
    <div className="flex flex-col h-full" style={{ background: t.bg }}>
      <ScreenHeader title="History" dark={dark}
        right={
          <button className="w-8 h-8 rounded-xl flex items-center justify-center active:scale-95"
                  style={{ background: t.surface }}>
            <Plus className="w-4 h-4" style={{ color: t.text2 }} />
          </button>
        } />

      <div className="px-5 pt-4 pb-3 shrink-0 flex flex-col gap-3">
        {/* Search */}
        <div className="flex items-center gap-3 px-3.5 py-3 rounded-2xl"
             style={{ background: t.surface }}>
          <Search className="w-4 h-4 shrink-0" style={{ color: t.text3 }} />
          <input className="flex-1 bg-transparent text-[14px] outline-none"
                 style={{ color: t.text }}
                 placeholder="Search conversations…"
                 value={query} onChange={e => setQuery(e.target.value)} />
        </div>
        {/* Filters */}
        <div className="flex gap-2 overflow-x-auto hide-scroll">
          {filters.map(f => (
            <Chip key={f} label={f} active={filter === f} onClick={() => setFilter(f)} />
          ))}
        </div>
      </div>

      <div className="flex-1 overflow-y-auto hide-scroll px-5 pb-5 flex flex-col gap-2">
        {filtered.map((item, i) => (
          <button
            key={item.id}
            onClick={() => navigate("chat")}
            className="w-full rounded-2xl p-4 text-left active:scale-[0.99] transition-all"
            style={{ background: t.surface, border: `1px solid ${t.border}` }}>
            <div className="flex items-start justify-between gap-3">
              <div className="flex items-start gap-3 flex-1 min-w-0">
                <ModelAvatar id={item.model} size={36} />
                <div className="flex-1 min-w-0">
                  <div className="flex items-center gap-2 mb-0.5">
                    <span className="text-[14px] font-semibold truncate" style={{ color: t.text }}>
                      {item.title}
                    </span>
                    {item.pinned && (
                      <Bookmark className="w-3.5 h-3.5 shrink-0" style={{ color: t.accent }} />
                    )}
                  </div>
                  <p className="text-[12px] truncate" style={{ color: t.text3 }}>{item.preview}</p>
                </div>
              </div>
              <div className="flex flex-col items-end gap-1 shrink-0">
                <span className="text-[11px]" style={{ color: t.text3 }}>{item.date}</span>
                <ModelPill id={item.model} dark={dark} />
              </div>
            </div>
          </button>
        ))}
      </div>
    </div>
  );
}

// ─── Screen: Profile ──────────────────────────────────────────────────────────
function ProfileScreen({ dark, navigate }: { dark: boolean; navigate: (s: Screen) => void }) {
  const t = getT(dark);

  return (
    <div className="flex flex-col h-full overflow-y-auto hide-scroll" style={{ background: t.bg }}>
      <ScreenHeader title="Profile" dark={dark}
        right={
          <button className="text-[14px] font-semibold active:scale-95" style={{ color: t.accent }}>
            Edit
          </button>
        } />

      <div className="px-5 pt-6 pb-8 flex flex-col gap-6">
        {/* Avatar card */}
        <div className="rounded-3xl p-6 flex flex-col items-center gap-4"
             style={{ background: t.surface }}>
          <div className="relative">
            <div className="w-20 h-20 rounded-full flex items-center justify-center text-2xl font-black text-white"
                 style={{ background: "linear-gradient(135deg, #6366F1, #EC4899)" }}>
              AM
            </div>
            <div className="absolute -bottom-1 -right-1 w-6 h-6 rounded-full flex items-center justify-center"
                 style={{ background: t.bg, border: `2px solid ${t.bg}` }}>
              <div className="w-4 h-4 rounded-full" style={{ background: "#22C55E" }} />
            </div>
          </div>
          <div className="text-center">
            <h2 className="text-[20px] font-bold" style={{ color: t.text }}>Alex Morgan</h2>
            <p className="text-[14px]" style={{ color: t.text2 }}>alex@nexusai.app</p>
          </div>
          <div className="flex items-center gap-2 px-4 py-2 rounded-full"
               style={{ background: "linear-gradient(135deg, #6366F1, #8B5CF6)" }}>
            <Crown className="w-3.5 h-3.5 text-yellow-300" />
            <span className="text-[13px] font-bold text-white">Pro Member</span>
          </div>
        </div>

        {/* Stats */}
        <div className="grid grid-cols-3 gap-3">
          {[
            { label: "Chats", value: "1,284" },
            { label: "Images", value: "347" },
            { label: "Days", value: "142" },
          ].map(s => (
            <div key={s.label} className="rounded-2xl p-4 text-center"
                 style={{ background: t.surface }}>
              <div className="text-[22px] font-bold mb-0.5" style={{ color: t.text }}>{s.value}</div>
              <div className="text-[12px]" style={{ color: t.text3 }}>{s.label}</div>
            </div>
          ))}
        </div>

        {/* Usage bar */}
        <div className="rounded-2xl p-5" style={{ background: t.surface }}>
          <div className="flex items-center justify-between mb-3">
            <span className="text-[14px] font-semibold" style={{ color: t.text }}>Monthly Credits</span>
            <span className="text-[13px] font-semibold" style={{ color: t.accent }}>8,450 / 10,000</span>
          </div>
          <div className="h-2 rounded-full overflow-hidden" style={{ background: t.surface2 }}>
            <div className="h-full rounded-full" style={{ width: "84.5%", background: "linear-gradient(to right, #6366F1, #8B5CF6)" }} />
          </div>
          <p className="text-[12px] mt-2" style={{ color: t.text3 }}>Resets in 12 days</p>
        </div>

        {/* Menu items */}
        <div className="rounded-2xl overflow-hidden" style={{ background: t.surface, border: `1px solid ${t.border}` }}>
          {[
            { icon: Crown, label: "Subscription", hint: "Pro" },
            { icon: Bell, label: "Notifications", hint: "" },
            { icon: Shield, label: "Privacy & Security", hint: "" },
            { icon: Share2, label: "Refer a Friend", hint: "Get 500 credits" },
          ].map((item, i) => {
            const Icon = item.icon;
            return (
              <button
                key={i}
                onClick={() => item.label === "Subscription" ? navigate("premium") : undefined}
                className="w-full flex items-center justify-between px-5 py-4 active:opacity-70 transition-opacity"
                style={{ borderBottom: i < 3 ? `1px solid ${t.border}` : "none" }}>
                <div className="flex items-center gap-3">
                  <div className="w-8 h-8 rounded-xl flex items-center justify-center"
                       style={{ background: t.accentBg }}>
                    <Icon className="w-4 h-4" style={{ color: t.accent }} />
                  </div>
                  <span className="text-[14px] font-medium" style={{ color: t.text }}>{item.label}</span>
                </div>
                <div className="flex items-center gap-2">
                  {item.hint && <span className="text-[12px]" style={{ color: t.text3 }}>{item.hint}</span>}
                  <ChevronRight className="w-4 h-4" style={{ color: t.text3 }} />
                </div>
              </button>
            );
          })}
        </div>
      </div>
    </div>
  );
}

// ─── Screen: Settings ─────────────────────────────────────────────────────────
function SettingsScreen({
  dark, setDark, navigate,
}: {
  dark: boolean; setDark: (d: boolean) => void; navigate: (s: Screen) => void;
}) {
  const t = getT(dark);
  const [toggles, setToggles] = useState<Record<string, boolean>>({
    darkMode: dark, streaming: true, saveChats: true, push: true,
  });
  const toggle = (key: string) => {
    if (key === "darkMode") setDark(!dark);
    setToggles(prev => ({ ...prev, [key]: !prev[key] }));
  };

  return (
    <div className="flex flex-col h-full" style={{ background: t.bg }}>
      <ScreenHeader title="Settings" dark={dark} />
      <div className="flex-1 overflow-y-auto hide-scroll px-5 py-5 flex flex-col gap-6">
        {SETTINGS_DATA.map(section => (
          <div key={section.section}>
            <p className="text-[11px] font-bold uppercase tracking-widest mb-3 px-1"
               style={{ color: t.text3 }}>
              {section.section}
            </p>
            <div className="rounded-2xl overflow-hidden"
                 style={{ background: t.surface, border: `1px solid ${t.border}` }}>
              {section.items.map((item, i) => {
                const Icon = item.icon;
                const isLast = i === section.items.length - 1;
                const on = (item as any).key ? (toggles[(item as any).key] || (item as any).defaultOn || false) : false;

                if (item.type === "danger") {
                  return (
                    <button key={i} onClick={item.label === "Sign Out" ? () => navigate("welcome") : undefined}
                            className="w-full flex items-center gap-3 px-5 py-4 active:opacity-70"
                            style={{ borderTop: i > 0 ? `1px solid ${t.border}` : "none" }}>
                      <Icon className="w-4 h-4" style={{ color: "#EF4444" }} />
                      <span className="text-[14px] font-medium" style={{ color: "#EF4444" }}>{item.label}</span>
                    </button>
                  );
                }
                if (item.type === "premium") {
                  return (
                    <button key={i} onClick={() => navigate("premium")}
                            className="w-full flex items-center justify-between px-5 py-4 active:opacity-70"
                            style={{ borderTop: i > 0 ? `1px solid ${t.border}` : "none" }}>
                      <div className="flex items-center gap-3">
                        <Icon className="w-4 h-4" style={{ color: "#F59E0B" }} />
                        <span className="text-[14px] font-semibold" style={{ color: "#F59E0B" }}>{item.label}</span>
                      </div>
                      <span className="text-[11px] font-black px-2 py-0.5 rounded-full text-white"
                            style={{ background: "linear-gradient(135deg, #F59E0B, #EF4444)" }}>PRO</span>
                    </button>
                  );
                }

                return (
                  <div key={i} className="flex items-center justify-between px-5 py-4"
                       style={{ borderTop: i > 0 ? `1px solid ${t.border}` : "none" }}>
                    <div className="flex items-center gap-3">
                      <Icon className="w-4 h-4" style={{ color: t.text2 }} />
                      <span className="text-[14px] font-medium" style={{ color: t.text }}>{item.label}</span>
                    </div>
                    {item.type === "toggle" && <Sw on={on} toggle={() => toggle((item as any).key)} />}
                    {item.type === "select" && (
                      <div className="flex items-center gap-1">
                        <span className="text-[13px]" style={{ color: t.text3 }}>{(item as any).value}</span>
                        <ChevronRight className="w-3.5 h-3.5" style={{ color: t.text3 }} />
                      </div>
                    )}
                    {item.type === "arrow" && <ChevronRight className="w-4 h-4" style={{ color: t.text3 }} />}
                  </div>
                );
              })}
            </div>
          </div>
        ))}

        {/* App version */}
        <p className="text-center text-[12px] pb-2" style={{ color: t.text3 }}>NexusAI · Version 2.4.1</p>
      </div>
    </div>
  );
}

// ─── Screen: Premium ──────────────────────────────────────────────────────────
function PremiumScreen({ dark, navigate }: { dark: boolean; navigate: (s: Screen) => void }) {
  const t = getT(dark);
  const [billing, setBilling] = useState<"monthly" | "annual">("annual");
  const [selected, setSelected] = useState<"pro" | "enterprise">("pro");

  const plans = [
    {
      id: "free" as const, name: "Free", price: { monthly: "$0", annual: "$0" },
      features: ["100 messages/day", "GPT-4o access", "5 image generations", "Standard support"],
      color: t.text3,
    },
    {
      id: "pro" as const, name: "Pro", price: { monthly: "$19", annual: "$12" },
      badge: billing === "annual" ? "Save 37%" : undefined,
      features: ["Unlimited messages", "All 3 AI models", "500 images/month", "Web search", "Priority support", "API access"],
      color: "#6366F1",
    },
    {
      id: "enterprise" as const, name: "Enterprise", price: { monthly: "$49", annual: "$39" },
      features: ["Everything in Pro", "Team workspace", "Custom fine-tuning", "SSO & SAML", "SLA guarantee", "Dedicated CSM"],
      color: "#D97706",
    },
  ];

  return (
    <div className="flex flex-col h-full" style={{ background: t.bg }}>
      {/* Hero */}
      <div className="relative px-6 pt-8 pb-8 text-center shrink-0"
           style={{ background: "linear-gradient(160deg, #1E1B4B 0%, #312E81 40%, #4C1D95 100%)" }}>
        <button onClick={() => navigate("settings")}
                className="absolute top-5 left-5 w-8 h-8 rounded-xl bg-white/10 flex items-center justify-center">
          <X className="w-4 h-4 text-white/70" />
        </button>
        <div className="w-14 h-14 rounded-2xl mx-auto mb-4 flex items-center justify-center"
             style={{ background: "rgba(255,255,255,0.15)" }}>
          <Crown className="w-7 h-7 text-yellow-400" />
        </div>
        <h2 className="text-[22px] font-bold text-white mb-2">Upgrade to Premium</h2>
        <p className="text-[14px] text-white/60 max-w-[220px] mx-auto">
          Unlimited AI access across every model
        </p>
      </div>

      {/* Billing toggle */}
      <div className="px-5 pt-5 pb-3 shrink-0">
        <div className="flex p-1 rounded-2xl" style={{ background: t.surface }}>
          {(["monthly", "annual"] as const).map(b => (
            <button key={b} onClick={() => setBilling(b)}
                    className="flex-1 flex items-center justify-center gap-2 py-2.5 rounded-xl text-[14px] font-semibold transition-all"
                    style={{
                      background: billing === b ? t.bg : "transparent",
                      color: billing === b ? t.text : t.text2,
                      boxShadow: billing === b ? t.shadow : "none",
                    }}>
              {b === "monthly" ? "Monthly" : "Annual"}
              {b === "annual" && (
                <span className="text-[10px] font-black px-1.5 py-0.5 rounded-full text-white"
                      style={{ background: "#10B981" }}>–37%</span>
              )}
            </button>
          ))}
        </div>
      </div>

      {/* Plans */}
      <div className="flex-1 overflow-y-auto hide-scroll px-5 pb-5 flex flex-col gap-3">
        {plans.map(plan => {
          const isSelectable = plan.id !== "free";
          const isSel = selected === plan.id;
          return (
            <button
              key={plan.id}
              onClick={() => isSelectable && setSelected(plan.id as "pro" | "enterprise")}
              className="w-full rounded-2xl p-5 text-left active:scale-[0.99] transition-all"
              style={{
                background: isSel ? (dark ? "#1A1840" : "#EEF2FF") : t.surface,
                border: `2px solid ${isSel ? plan.color : t.border}`,
              }}>
              <div className="flex items-start justify-between mb-4">
                <div>
                  <div className="flex items-center gap-2 mb-1">
                    <span className="text-[16px] font-bold" style={{ color: t.text }}>{plan.name}</span>
                    {plan.badge && (
                      <span className="text-[10px] font-black px-2 py-0.5 rounded-full text-white"
                            style={{ background: "#10B981" }}>{plan.badge}</span>
                    )}
                  </div>
                  <div className="flex items-baseline gap-1">
                    <span className="text-[28px] font-black" style={{ color: plan.color }}>
                      {plan.price[billing]}
                    </span>
                    <span className="text-[13px]" style={{ color: t.text3 }}>/mo</span>
                  </div>
                </div>
                {isSel && (
                  <div className="w-6 h-6 rounded-full flex items-center justify-center"
                       style={{ background: plan.color }}>
                    <Check className="w-3.5 h-3.5 text-white" />
                  </div>
                )}
              </div>
              <div className="flex flex-col gap-2">
                {plan.features.map(f => (
                  <div key={f} className="flex items-center gap-2.5">
                    <Check className="w-3.5 h-3.5 shrink-0" style={{ color: plan.color || t.text3 }} />
                    <span className="text-[13px]" style={{ color: t.text2 }}>{f}</span>
                  </div>
                ))}
              </div>
            </button>
          );
        })}

        <button
          className="w-full py-4 rounded-2xl text-[15px] font-bold text-white active:scale-[0.98] transition-transform mt-1"
          style={{ background: "linear-gradient(135deg, #6366F1, #8B5CF6)" }}>
          Start {billing === "annual" ? "Annual" : "Monthly"} Plan →
        </button>
        <p className="text-center text-[12px]" style={{ color: t.text3 }}>
          Cancel anytime. No hidden fees.
        </p>
      </div>
    </div>
  );
}

// ─── Generate Modal ────────────────────────────────────────────────────────────
function GenerateModal({
  dark, onClose, navigate,
}: {
  dark: boolean; onClose: () => void; navigate: (s: Screen) => void;
}) {
  const t = getT(dark);
  return (
    <div className="absolute inset-0 z-30 flex flex-col justify-end fade-in"
         style={{ background: "rgba(0,0,0,0.4)" }}
         onClick={onClose}>
      <div className="rounded-t-3xl p-6 pb-8 sheet-up" style={{ background: t.bg }}
           onClick={e => e.stopPropagation()}>
        <div className="w-10 h-1 rounded-full mx-auto mb-6" style={{ background: t.surface2 }} />
        <p className="text-[11px] font-bold uppercase tracking-widest mb-4" style={{ color: t.text3 }}>Create</p>
        <div className="flex flex-col gap-3">
          {[
            { icon: ImageIcon, label: "Generate Image", hint: "Text to image with DALL-E 3 & SDXL", screen: "image" as Screen, color: "#6366F1" },
            { icon: Camera, label: "Analyze Photo", hint: "Upload a photo for AI vision analysis", screen: "photo" as Screen, color: "#10A37F" },
          ].map(opt => {
            const Icon = opt.icon;
            return (
              <button
                key={opt.label}
                onClick={() => { onClose(); navigate(opt.screen); }}
                className="flex items-center gap-4 p-4 rounded-2xl active:scale-[0.99] transition-all"
                style={{ background: t.surface, border: `1px solid ${t.border}` }}>
                <div className="w-11 h-11 rounded-2xl flex items-center justify-center shrink-0"
                     style={{ background: `${opt.color}18` }}>
                  <Icon className="w-5 h-5" style={{ color: opt.color }} />
                </div>
                <div className="text-left">
                  <p className="text-[15px] font-semibold" style={{ color: t.text }}>{opt.label}</p>
                  <p className="text-[12px]" style={{ color: t.text3 }}>{opt.hint}</p>
                </div>
                <ChevronRight className="w-4 h-4 ml-auto shrink-0" style={{ color: t.text3 }} />
              </button>
            );
          })}
        </div>
      </div>
    </div>
  );
}

// ─── Bottom Nav ────────────────────────────────────────────────────────────────
function BottomNav({
  dark, screen, onNavigate,
}: {
  dark: boolean; screen: Screen; onNavigate: (s: Screen | null) => void;
}) {
  const t = getT(dark);
  const nav = [
    { icon: MessageSquare, label: "Chat", screen: "chat" as Screen },
    { icon: Clock, label: "History", screen: "history" as Screen },
    { icon: Plus, label: "", screen: null },
    { icon: User, label: "Profile", screen: "profile" as Screen },
    { icon: SettingsIcon, label: "Settings", screen: "settings" as Screen },
  ];

  return (
    <div className="shrink-0 flex items-center px-2 pt-2 pb-5"
         style={{ background: t.bg, borderTop: `1px solid ${t.border}`, height: 80 }}>
      {nav.map((item, i) => {
        const Icon = item.icon;
        const active = item.screen !== null && screen === item.screen;
        const isCenter = i === 2;

        return (
          <button
            key={i}
            onClick={() => onNavigate(item.screen)}
            className="flex-1 flex flex-col items-center justify-center gap-0.5 active:scale-90 transition-transform"
          >
            {isCenter ? (
              <div className="w-12 h-12 -mt-5 rounded-2xl flex items-center justify-center shadow-lg"
                   style={{ background: "linear-gradient(135deg, #6366F1, #8B5CF6)" }}>
                <Plus className="w-5 h-5 text-white" />
              </div>
            ) : (
              <>
                <Icon className="w-5 h-5 transition-all"
                      style={{ color: active ? t.accent : t.text3 }} />
                <span className="text-[10px] font-medium" style={{ color: active ? t.accent : t.text3 }}>
                  {item.label}
                </span>
              </>
            )}
          </button>
        );
      })}
    </div>
  );
}

// ─── App Shell ────────────────────────────────────────────────────────────────
function AppShell({ initialDark }: { initialDark: boolean }) {
  const [dark, setDark] = useState(initialDark);
  const [stack, setStack] = useState<Screen[]>(["welcome"]);
  const [model, setModel] = useState<ModelId>("gpt4");
  const [showGenModal, setShowGenModal] = useState(false);

  const screen = stack[stack.length - 1];
  const navigate = (s: Screen) => setStack(prev => [...prev, s]);
  const goBack = () => setStack(prev => (prev.length > 1 ? prev.slice(0, -1) : prev));
  const noNav: Screen[] = ["welcome", "auth", "models", "premium", "image", "photo"];
  const showNav = !noNav.includes(screen);
  const t = getT(dark);

  const screenProps = { dark, navigate };

  return (
    <div className="flex flex-col h-full relative overflow-hidden" style={{ background: t.bg }}>
      {screen !== "welcome" && screen !== "auth" && <StatusBar dark={dark} />}
      {(screen === "welcome" || screen === "auth") && (
        <div style={{ height: 44 }} />
      )}
      <DynamicIsland />

      <div className="flex-1 overflow-hidden relative">
        {screen === "welcome" && <WelcomeScreen {...screenProps} />}
        {screen === "auth" && <AuthScreen {...screenProps} />}
        {screen === "chat" && <ChatScreen dark={dark} navigate={navigate} model={model} setModel={setModel} />}
        {screen === "models" && <ModelSelectScreen dark={dark} navigate={navigate} model={model} setModel={setModel} />}
        {screen === "image" && <ImageGenScreen dark={dark} navigate={goBack} />}
        {screen === "photo" && <PhotoScreen dark={dark} navigate={goBack} />}
        {screen === "history" && <HistoryScreen {...screenProps} />}
        {screen === "profile" && <ProfileScreen dark={dark} navigate={navigate} />}
        {screen === "settings" && <SettingsScreen dark={dark} setDark={setDark} navigate={navigate} />}
        {screen === "premium" && <PremiumScreen dark={dark} navigate={navigate} />}

        {showGenModal && (
          <GenerateModal dark={dark} onClose={() => setShowGenModal(false)} navigate={navigate} />
        )}
      </div>

      {showNav && (
        <BottomNav
          dark={dark}
          screen={screen}
          onNavigate={s => {
            if (s === null) setShowGenModal(true);
            else navigate(s);
          }}
        />
      )}
    </div>
  );
}

// ─── Outer App ────────────────────────────────────────────────────────────────
export default function App() {
  const [darkOuter, setDarkOuter] = useState(true);
  const [activeDemo, setActiveDemo] = useState<Screen>("welcome");

  const screens: { id: Screen; label: string }[] = [
    { id: "welcome", label: "Welcome" },
    { id: "auth", label: "Auth" },
    { id: "chat", label: "Chat" },
    { id: "models", label: "Models" },
    { id: "image", label: "Image Gen" },
    { id: "photo", label: "Photo AI" },
    { id: "history", label: "History" },
    { id: "profile", label: "Profile" },
    { id: "settings", label: "Settings" },
    { id: "premium", label: "Premium" },
  ];

  return (
    <>
      <style>{CSS}</style>
      <div className="min-h-screen flex flex-col" style={{ background: darkOuter ? "#0A0A0D" : "#F0F0F5" }}>
        {/* Controls bar */}
        <div className="w-full flex items-center justify-between px-8 py-4 shrink-0">
          <div className="flex items-center gap-2.5">
            <div className="w-7 h-7 rounded-lg flex items-center justify-center"
                 style={{ background: "linear-gradient(135deg, #6366F1, #8B5CF6)" }}>
              <Sparkles className="w-3.5 h-3.5 text-white" />
            </div>
            <span className="text-[15px] font-bold" style={{ color: darkOuter ? "#F0F0F5" : "#0A0A0A" }}>
              NexusAI
            </span>
            <span className="text-[11px] font-semibold px-2 py-0.5 rounded-full ml-1"
                  style={{ background: "rgba(99,102,241,0.2)", color: "#818CF8" }}>
              Design System
            </span>
          </div>
          <button
            onClick={() => setDarkOuter(!darkOuter)}
            className="flex items-center gap-2 px-3 py-1.5 rounded-xl text-[13px] font-medium transition-all"
            style={{
              background: darkOuter ? "rgba(255,255,255,0.07)" : "rgba(0,0,0,0.07)",
              color: darkOuter ? "#9090A0" : "#6B6B6B",
              border: `1px solid ${darkOuter ? "rgba(255,255,255,0.1)" : "rgba(0,0,0,0.1)"}`,
            }}>
            {darkOuter ? <Sun className="w-3.5 h-3.5" /> : <Moon className="w-3.5 h-3.5" />}
            {darkOuter ? "Light" : "Dark"}
          </button>
        </div>

        {/* Screen nav */}
        <div className="flex gap-2 px-8 pb-5 overflow-x-auto hide-scroll shrink-0">
          {screens.map(s => (
            <button
              key={s.id}
              onClick={() => setActiveDemo(s.id)}
              className="shrink-0 px-3 py-1.5 rounded-xl text-[12px] font-semibold transition-all active:scale-95"
              style={{
                background: activeDemo === s.id ? "#6366F1" : (darkOuter ? "rgba(255,255,255,0.07)" : "rgba(0,0,0,0.07)"),
                color: activeDemo === s.id ? "#fff" : (darkOuter ? "#9090A0" : "#6B6B6B"),
              }}>
              {s.label}
            </button>
          ))}
        </div>

        {/* Device frames */}
        <div className="flex-1 flex items-start justify-center gap-10 px-8 pb-12 overflow-x-auto hide-scroll">
          {/* Mobile frame */}
          <div className="shrink-0 flex flex-col items-center gap-4">
            <p className="text-[11px] font-bold uppercase tracking-widest"
               style={{ color: darkOuter ? "rgba(255,255,255,0.25)" : "rgba(0,0,0,0.3)" }}>
              iPhone · Mobile
            </p>
            <div
              className="relative overflow-hidden"
              style={{
                width: 390, height: 844,
                borderRadius: 54,
                border: `8px solid ${darkOuter ? "#2A2A2F" : "#C8C8CE"}`,
                boxShadow: darkOuter
                  ? "0 60px 120px rgba(0,0,0,0.8), inset 0 0 0 1px rgba(255,255,255,0.06)"
                  : "0 40px 80px rgba(0,0,0,0.25), inset 0 0 0 1px rgba(0,0,0,0.08)",
              }}>
              {/* Side buttons */}
              <div className="absolute -left-3 top-28 w-1.5 h-8 rounded-l-lg"
                   style={{ background: darkOuter ? "#333" : "#B8B8BE" }} />
              <div className="absolute -left-3 top-44 w-1.5 h-12 rounded-l-lg"
                   style={{ background: darkOuter ? "#333" : "#B8B8BE" }} />
              <div className="absolute -left-3 top-60 w-1.5 h-12 rounded-l-lg"
                   style={{ background: darkOuter ? "#333" : "#B8B8BE" }} />
              <div className="absolute -right-3 top-36 w-1.5 h-16 rounded-r-lg"
                   style={{ background: darkOuter ? "#333" : "#B8B8BE" }} />

              {/* Screen shortcut: jumps to selected demo screen */}
              <AppShell key={activeDemo + "-mobile"} initialDark={!darkOuter ? false : true} />
            </div>
          </div>

          {/* Web frame */}
          <div className="shrink-0 flex flex-col items-center gap-4">
            <p className="text-[11px] font-bold uppercase tracking-widest"
               style={{ color: darkOuter ? "rgba(255,255,255,0.25)" : "rgba(0,0,0,0.3)" }}>
              Web · Desktop
            </p>
            <div
              className="rounded-2xl overflow-hidden"
              style={{
                width: 900, height: 588,
                border: `1px solid ${darkOuter ? "rgba(255,255,255,0.1)" : "rgba(0,0,0,0.12)"}`,
                boxShadow: darkOuter ? "0 40px 80px rgba(0,0,0,0.6)" : "0 20px 60px rgba(0,0,0,0.15)",
              }}>
              <WebView dark={!darkOuter ? false : true} screen={activeDemo} />
            </div>
          </div>
        </div>
      </div>
    </>
  );
}

// ─── Web layout view ──────────────────────────────────────────────────────────
function WebView({ dark, screen }: { dark: boolean; screen: Screen }) {
  const t = getT(dark);
  const [model, setModel] = useState<ModelId>("gpt4");
  const [webScreen, setWebScreen] = useState<Screen>(screen);
  const m = MODELS.find(m => m.id === model)!;

  const navItems = [
    { icon: MessageSquare, label: "Chat", id: "chat" as Screen },
    { icon: Clock, label: "History", id: "history" as Screen },
    { icon: ImageIcon, label: "Generate", id: "image" as Screen },
    { icon: User, label: "Profile", id: "profile" as Screen },
    { icon: SettingsIcon, label: "Settings", id: "settings" as Screen },
  ];

  return (
    <div className="flex h-full" style={{ background: t.bg }}>
      {/* Sidebar */}
      <div className="w-56 flex flex-col py-4 shrink-0"
           style={{ background: t.surface, borderRight: `1px solid ${t.border}` }}>
        {/* Logo */}
        <div className="flex items-center gap-2.5 px-4 mb-6">
          <div className="w-8 h-8 rounded-xl flex items-center justify-center"
               style={{ background: "linear-gradient(135deg, #6366F1, #8B5CF6)" }}>
            <Sparkles className="w-4 h-4 text-white" />
          </div>
          <span className="text-[15px] font-bold" style={{ color: t.text }}>NexusAI</span>
        </div>

        {/* Model selector */}
        <div className="mx-3 mb-4 p-2.5 rounded-xl" style={{ background: t.bg, border: `1px solid ${t.border}` }}>
          <p className="text-[10px] font-bold uppercase tracking-wider mb-2 px-1" style={{ color: t.text3 }}>Active Model</p>
          {MODELS.map(m_ => (
            <button
              key={m_.id}
              onClick={() => setModel(m_.id)}
              className="w-full flex items-center gap-2.5 px-2 py-2 rounded-lg transition-all"
              style={{ background: model === m_.id ? t.surface : "transparent" }}>
              <div className="w-6 h-6 rounded-lg flex items-center justify-center text-[11px] font-black text-white"
                   style={{ background: m_.color }}>{m_.initial}</div>
              <span className="text-[13px] font-medium" style={{ color: t.text }}>{m_.name}</span>
              {model === m_.id && <Check className="w-3.5 h-3.5 ml-auto" style={{ color: m_.color }} />}
            </button>
          ))}
        </div>

        {/* Nav */}
        <nav className="flex-1 px-2 flex flex-col gap-1">
          {navItems.map(item => {
            const Icon = item.icon;
            const active = webScreen === item.id;
            return (
              <button
                key={item.id}
                onClick={() => setWebScreen(item.id)}
                className="flex items-center gap-3 px-3 py-2.5 rounded-xl text-[13px] font-medium transition-all"
                style={{
                  background: active ? t.accentBg : "transparent",
                  color: active ? t.accent : t.text2,
                }}>
                <Icon className="w-4 h-4" />
                {item.label}
              </button>
            );
          })}
        </nav>

        {/* User */}
        <div className="mx-3 p-2.5 rounded-xl flex items-center gap-2.5"
             style={{ background: t.bg, border: `1px solid ${t.border}` }}>
          <div className="w-8 h-8 rounded-full flex items-center justify-center text-[11px] font-black text-white"
               style={{ background: "linear-gradient(135deg, #6366F1, #EC4899)" }}>AM</div>
          <div className="flex-1 min-w-0">
            <p className="text-[12px] font-semibold truncate" style={{ color: t.text }}>Alex Morgan</p>
            <p className="text-[10px] truncate" style={{ color: t.text3 }}>Pro Plan</p>
          </div>
          <Crown className="w-3.5 h-3.5 shrink-0" style={{ color: "#F59E0B" }} />
        </div>
      </div>

      {/* Main area */}
      <div className="flex-1 flex flex-col overflow-hidden">
        {/* Web chat view */}
        <div className="flex-1 flex flex-col" style={{ background: t.bg }}>
          {/* Top bar */}
          <div className="flex items-center justify-between px-6 py-3 shrink-0"
               style={{ borderBottom: `1px solid ${t.border}` }}>
            <div className="flex items-center gap-2">
              <ModelAvatar id={model} size={26} />
              <span className="text-[14px] font-semibold" style={{ color: t.text }}>{m.name} — {m.version}</span>
              <span className="w-2 h-2 rounded-full" style={{ background: "#22C55E" }} />
            </div>
            <div className="flex items-center gap-2">
              <button className="flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-[12px] font-medium active:scale-95"
                      style={{ background: t.surface, color: t.text2 }}>
                <Plus className="w-3.5 h-3.5" /> New Chat
              </button>
              <button className="w-8 h-8 rounded-xl flex items-center justify-center"
                      style={{ background: t.surface }}>
                <MoreHorizontal className="w-4 h-4" style={{ color: t.text2 }} />
              </button>
            </div>
          </div>

          {/* Messages */}
          <div className="flex-1 overflow-y-auto hide-scroll px-12 py-6 flex flex-col gap-6 max-w-3xl mx-auto w-full">
            {MESSAGES_INIT.map((msg, i) => (
              <div key={i} className={`flex gap-4 ${msg.role === "user" ? "flex-row-reverse" : ""}`}>
                {msg.role === "ai" && <ModelAvatar id={model} size={32} />}
                {msg.role === "user" && (
                  <div className="w-8 h-8 rounded-full flex items-center justify-center text-[11px] font-black text-white shrink-0"
                       style={{ background: "linear-gradient(135deg, #6366F1, #EC4899)" }}>AM</div>
                )}
                <div className="max-w-[72%]">
                  <div className="rounded-2xl px-5 py-3.5 text-[14px] leading-relaxed"
                       style={{
                         background: msg.role === "user" ? t.accent : t.surface,
                         color: msg.role === "user" ? "#fff" : t.text,
                       }}>
                    {msg.content}
                    {(msg as any).code && (
                      <div className="mt-3 rounded-xl overflow-hidden"
                           style={{ background: dark ? "#0A0A0D" : "#1A1A2E" }}>
                        <div className="flex items-center justify-between px-4 py-2"
                             style={{ borderBottom: "1px solid rgba(255,255,255,0.07)" }}>
                          <span className="text-[11px] font-mono text-emerald-400">python</span>
                          <button className="text-[11px]" style={{ color: "rgba(255,255,255,0.4)" }}>Copy</button>
                        </div>
                        <pre className="text-[12px] p-4 overflow-x-auto hide-scroll leading-relaxed"
                             style={{ color: "#7DD3FC", fontFamily: "'JetBrains Mono', monospace" }}>
                          {(msg as any).code}
                        </pre>
                      </div>
                    )}
                  </div>
                  {msg.role === "ai" && (
                    <div className="flex gap-2 mt-2 pl-1">
                      {[ThumbsUp, ThumbsDown, Copy, RefreshCw].map((Icon, j) => (
                        <button key={j} className="w-6 h-6 flex items-center justify-center rounded-lg active:scale-90">
                          <Icon className="w-3 h-3" style={{ color: t.text3 }} />
                        </button>
                      ))}
                    </div>
                  )}
                </div>
              </div>
            ))}
          </div>

          {/* Web input */}
          <div className="px-12 py-4 shrink-0 max-w-3xl mx-auto w-full">
            <div className="flex items-end gap-3 px-5 py-3.5 rounded-2xl"
                 style={{ background: t.surface, border: `1px solid ${t.border}` }}>
              <button className="shrink-0"><Paperclip className="w-4 h-4" style={{ color: t.text3 }} /></button>
              <input className="flex-1 bg-transparent text-[14px] outline-none"
                     style={{ color: t.text }}
                     placeholder={`Message ${m.name}…`} />
              <button className="shrink-0"><Mic className="w-4 h-4" style={{ color: t.text3 }} /></button>
              <button className="w-8 h-8 rounded-xl flex items-center justify-center shrink-0"
                      style={{ background: m.color }}>
                <Send className="w-3.5 h-3.5 text-white" />
              </button>
            </div>
            <p className="text-center text-[11px] mt-2" style={{ color: t.text3 }}>
              NexusAI can make mistakes. Consider checking important information.
            </p>
          </div>
        </div>
      </div>
    </div>
  );
}
