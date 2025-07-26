Welcome to the VYNTRAX-DIGITAL wiki!
import React from "react";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { useState } from "react";
import { MoveRight } from "lucide-react";
import { motion } from "framer-motion";
import Link from "next/link";

export default function Home() {
  const [loggedIn, setLoggedIn] = useState(false);
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [registered, setRegistered] = useState(false);
  const [registration, setRegistration] = useState({ email: "", password: "" });

  const handleLogin = (e) => {
    e.preventDefault();
    if (email === "admin@plr.com" && password === "123456") {
      setLoggedIn(true);
    } else {
      alert("Credenciais inválidas");
    }
  };

  const handleRegister = (e) => {
    e.preventDefault();
    if (registration.email && registration.password) {
      setRegistered(true);
      alert("Cadastro realizado com sucesso!");
    }
  };

  const handleContact = (e) => {
    e.preventDefault();
    alert("Mensagem enviada com sucesso!");
  };

  const currentYear = new Date().getFullYear();

  return (
    <div className="min-h-screen bg-[#F9FAFB] text-[#1F2937] font-sans flex flex-col justify-between">
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; }
      `}</style>

      <div className="p-6">
        <motion.h1
          initial={{ opacity: 0, y: -20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.6 }}
          className="text-4xl font-bold text-center text-[#5B21B6] mb-2 tracking-tight"
        >
          🔥 VYNTRAX DIGITAL 🔥
        </motion.h1>
        <p className="text-center mb-6 text-gray-600">Sua plataforma de produtos digitais PLR</p>

        {!loggedIn ? (
          <div className="grid md:grid-cols-2 gap-6">
            <motion.form
              onSubmit={handleLogin}
              className="bg-white p-6 rounded-2xl shadow-md transition duration-300"
              initial={{ opacity: 0, x: -20 }}
              animate={{ opacity: 1, x: 0 }}
              transition={{ duration: 0.6 }}
            >
              <h2 className="text-xl font-semibold mb-4">Login</h2>
              <Input placeholder="Email" value={email} onChange={(e) => setEmail(e.target.value)} className="mb-4" />
              <Input type="password" placeholder="Senha" value={password} onChange={(e) => setPassword(e.target.value)} className="mb-6" />
              <Button className="w-full bg-[#2563EB] hover:bg-[#1D4ED8] text-white" type="submit">
                Entrar
              </Button>
            </motion.form>

            <motion.form
              onSubmit={handleRegister}
              className="bg-white p-6 rounded-2xl shadow-md transition duration-300"
              initial={{ opacity: 0, x: 20 }}
              animate={{ opacity: 1, x: 0 }}
              transition={{ duration: 0.6 }}
            >
              <h2 className="text-xl font-semibold mb-4">Cadastro</h2>
              <Input placeholder="Novo Email" value={registration.email} onChange={(e) => setRegistration({ ...registration, email: e.target.value })} className="mb-4" />
              <Input type="password" placeholder="Nova Senha" value={registration.password} onChange={(e) => setRegistration({ ...registration, password: e.target.value })} className="mb-6" />
              <Button className="w-full bg-[#2563EB] hover:bg-[#1D4ED8] text-white" type="submit">
                Cadastrar
              </Button>
            </motion.form>
          </div>
        ) : (
          <motion.div className="grid grid-cols-1 md:grid-cols-3 gap-6" initial={{ opacity: 0 }} animate={{ opacity: 1 }} transition={{ duration: 0.6 }}>
            {[1, 2, 3].map((item) => (
              <Card key={item} className="rounded-2xl shadow-lg border border-[#E5E7EB] bg-white transition duration-300 hover:shadow-xl">
                <CardContent className="p-4">
                  <h3 className="text-lg font-bold mb-2">Produto PLR {item}</h3>
                  <p className="text-sm mb-4 text-gray-600">
                    Descrição rápida do conteúdo digital PLR número {item}. Ideal para revenda.
                  </p>
                  <div className="aspect-video mb-4">
                    <iframe
                      width="100%"
                      height="100%"
                      src={`https://www.youtube.com/embed/dQw4w9WgXcQ?rel=0&autoplay=0&mute=1`}
                      title={`Video Produto ${item}`}
                      frameBorder="0"
                      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
                      allowFullScreen
                    ></iframe>
                  </div>
                  <Link href={`/produto/${item}`} className="w-full block">
                    <Button className="w-full bg-[#2563EB] hover:bg-[#1D4ED8] text-white flex items-center justify-center gap-2">
                      Ver Produto <MoveRight size={18} />
                    </Button>
                  </Link>
                </CardContent>
              </Card>
            ))}
          </motion.div>
        )}
      </div>

      <footer className="bg-white py-4 text-center text-[#6B7280] border-t mt-12">
        <p>&copy; {currentYear} VYNTRAX DIGITAL. Todos os direitos reservados.</p>
        <div className="mt-2 space-x-4">
          <a href="https://instagram.com/vyntraxdigital" target="_blank" className="hover:underline">Instagram</a>
          <a href="https://wa.me/258840000000" target="_blank" className="hover:underline">WhatsApp</a>
          <a href="#sobre" className="hover:underline">Sobre Nós</a>
          <a href="#contato" className="hover:underline">Contato</a>
        </div>
      </footer>

      <div id="sobre" className="p-6 bg-white text-center">
        <h2 className="text-2xl font-bold mb-2">Sobre Nós</h2>
        <p className="text-gray-600 max-w-2xl mx-auto">
          A VYNTRAX DIGITAL é uma empresa especializada em produtos digitais PLR prontos para revenda.
          Nossa missão é oferecer soluções lucrativas para empreendedores digitais e afiliados que desejam
          iniciar ou escalar seus negócios online com produtos validados.
        </p>
      </div>

      <div id="contato" className="p-6 bg-[#F9FAFB] text-center">
        <h2 className="text-2xl font-bold mb-2">Contato</h2>
        <form onSubmit={handleContact} className="max-w-md mx-auto">
          <Input placeholder="Seu nome" className="mb-4" required />
          <Input placeholder="Seu email" type="email" className="mb-4" required />
          <textarea placeholder="Sua mensagem" className="w-full p-2 border rounded mb-4" rows="4" required></textarea>
          <Button type="submit" className="w-full bg-[#2563EB] hover:bg-[#1D4ED8] text-white">Enviar Mensagem</Button>
        </form>
      </div>

      {/* Chatbot Flutuante */}
      <div className="fixed bottom-4 right-4 z-50">
        <button
          className="bg-[#5B21B6] hover:bg-[#4C1D95] text-white rounded-full p-4 shadow-lg"
          onClick={() => alert("Chatbot IA em breve...")}
        >
          🤖
        </button>
      </div>
    </div>
  );
}
