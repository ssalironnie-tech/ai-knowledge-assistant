# ai-knowledge-assistant// FULL MVP FRONTEND (AI INTERNAL KNOWLEDGE SAAS)
// React + Tailwind – Frontend MVP Structure

import { useState } from "react";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { Upload, Send, FileText } from "lucide-react";

export default function KnowledgeSaaSMVP() {
  const [view, setView] = useState("chat");

  return (
    <div className="min-h-screen bg-gray-50">
      {/* TOP NAV */}
      <header className="bg-white border-b">
        <div className="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
          <h1 className="font-bold text-lg">AI Knowledge Assistant</h1>
          <div className="flex gap-3">
            <Button variant={view === "chat" ? "default" : "outline"} onClick={() => setView("chat")}>
              Chat
            </Button>
            <Button variant={view === "admin" ? "default" : "outline"} onClick={() => setView("admin")}>
              Admin
            </Button>
          </div>
        </div>
      </header>

      {/* CONTENT */}
      <main className="max-w-7xl mx-auto px-6 py-10">
        {view === "chat" ? <ChatUI /> : <AdminDashboard />}
      </main>
    </div>
  );
}

/* ================= CHAT UI ================= */
function ChatUI() {
  const [messages, setMessages] = useState([
    { role: "ai", text: "Hello! Ask me anything about your company documents." },
  ]);
  const [input, setInput] = useState("");

  const sendMessage = () => {
    if (!input) return;
    setMessages([...messages, { role: "user", text: input }, { role: "ai", text: "Answer pulled from company policy document." }]);
    setInput("");
  };

  return (
    <Card className="rounded-2xl shadow-sm">
      <CardContent className="p-6 flex flex-col h-[70vh]">
        <div className="flex-1 overflow-y-auto space-y-4">
          {messages.map((msg, i) => (
            <div key={i} className={`p-3 rounded-xl max-w-xl ${msg.role === "user" ? "bg-indigo-600 text-white ml-auto" : "bg-gray-100"}`}>
              {msg.text}
              {msg.role === "ai" && (
                <p className="text-xs text-gray-500 mt-1">Source: HR_Policy.pdf</p>
              )}
            </div>
          ))}
        </div>
        <div className="mt-4 flex gap-2">
          <input
            value={input}
            onChange={(e) => setInput(e.target.value)}
            placeholder="Ask a question..."
            className="flex-1 border rounded-xl px-4"
          />
          <Button onClick={sendMessage} className="rounded-xl">
            <Send size={16} />
          </Button>
        </div>
      </CardContent>
    </Card>
  );
}

/* ================= ADMIN DASHBOARD ================= */
function AdminDashboard() {
  return (
    <div className="grid md:grid-cols-3 gap-6">
      {/* Upload */}
      <Card className="rounded-2xl">
        <CardContent className="p-6 text-center">
          <Upload className="mx-auto mb-3 text-indigo-600" />
          <h3 className="font-semibold mb-2">Upload Documents</h3>
          <p className="text-sm text-gray-500 mb-4">PDF, Word, or Text files</p>
          <Button className="rounded-xl">Upload File</Button>
        </CardContent>
      </Card>

      {/* Documents */}
      <Card className="rounded-2xl md:col-span-2">
        <CardContent className="p-6">
          <h3 className="font-semibold mb-4">Company Documents</h3>
          <ul className="space-y-3">
            {["HR_Policy.pdf", "Onboarding_Guide.docx", "Finance_SOP.pdf"].map((doc, i) => (
              <li key={i} className="flex items-center justify-between border rounded-xl px-4 py-3">
                <span className="flex items-center gap-2"><FileText size={16}/> {doc}</span>
                <span className="text-xs text-green-600">Processed</span>
              </li>
            ))}
          </ul>
        </CardContent>
      </Card>
    </div>
  );
}
