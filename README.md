export default function FuturisticAIAgencyWebsite() { const services = [ { title: 'AI Automation', description: 'Automate repetitive business tasks with intelligent AI workflows.', }, { title: 'Web Development', description: 'Modern websites and web apps designed for speed and scalability.', }, { title: 'Brand Strategy', description: 'Create a powerful digital identity that attracts customers.', }, ];

const projects = [ { name: 'Nova Finance', category: 'Fintech Platform', }, { name: 'Vision AI', category: 'AI Startup', }, { name: 'Pulse Media', category: 'Creative Agency', }, ];

return ( <div className="bg-black text-white min-h-screen font-sans overflow-x-hidden"> {/* Background Glow */} <div className="absolute inset-0 overflow-hidden pointer-events-none"> <div className="absolute top-0 left-0 w-[500px] h-[500px] bg-cyan-500/20 blur-[140px] rounded-full" /> <div className="absolute bottom-0 right-0 w-[500px] h-[500px] bg-purple-500/20 blur-[140px] rounded-full" /> </div>

{/* Navbar */}
  <header className="sticky top-0 z-50 backdrop-blur-xl border-b border-white/10 bg-black/60">
    <div className="max-w-7xl mx-auto px-6 py-5 flex items-center justify-between">
      <h1 className="text-2xl font-extrabold tracking-widest">
        NEXORA
      </h1>

      <nav className="hidden md:flex items-center gap-8 text-gray-300">
        <a href="#home" className="hover:text-white transition">Home</a>
        <a href="#services" className="hover:text-white transition">Services</a>
        <a href="#projects" className="hover:text-white transition">Projects</a>
        <a href="#contact" className="hover:text-white transition">Contact</a>
      </nav>

      <button className="bg-white text-black px-5 py-2 rounded-full font-semibold hover:scale-105 transition">
        Start Project
      </button>
    </div>
  </header>

  {/* Hero Section */}
  <section
    id="home"
    className="relative max-w-7xl mx-auto px-6 pt-32 pb-24 grid lg:grid-cols-2 gap-16 items-center"
  >
    <div>
      <p className="uppercase tracking-[0.4em] text-cyan-400 text-sm mb-5">
        Future Driven Agency
      </p>

      <h2 className="text-5xl md:text-7xl font-black leading-tight">
        Designing The Future Of Digital Experiences.
      </h2>

      <p className="mt-8 text-gray-400 text-lg leading-relaxed max-w-xl">
        We build futuristic AI-powered websites, brands, and products for
        startups, creators, and innovative businesses worldwide.
      </p>

      <div className="flex flex-wrap gap-4 mt-10">
        <button className="bg-cyan-400 text-black px-8 py-4 rounded-full font-bold hover:scale-105 transition">
          Get Started
        </button>

        <button className="border border-white/20 px-8 py-4 rounded-full hover:bg-white/10 transition">
          View Portfolio
        </button>
      </div>
    </div>

    <div className="relative">
      <div className="bg-gradient-to-br from-cyan-500/20 to-purple-500/20 border border-white/10 rounded-[2rem] p-10 backdrop-blur-xl shadow-2xl">
        <div className="space-y-6">
          <div className="bg-black/40 border border-white/10 rounded-2xl p-6">
            <p className="text-gray-400 text-sm mb-2">Performance</p>
            <h3 className="text-4xl font-bold">99.9%</h3>
          </div>

          <div className="grid grid-cols-2 gap-5">
            <div className="bg-black/40 border border-white/10 rounded-2xl p-6">
              <p className="text-gray-400 text-sm">Clients</p>
              <h3 className="text-3xl font-bold mt-2">250+</h3>
            </div>

            <div className="bg-black/40 border border-white/10 rounded-2xl p-6">
              <p className="text-gray-400 text-sm">Projects</p>
              <h3 className="text-3xl font-bold mt-2">480+</h3>
            </div>
          </div>

          <div className="bg-black/40 border border-white/10 rounded-2xl p-6">
            <p className="text-gray-400 text-sm mb-3">AI Insights</p>
            <div className="h-3 rounded-full bg-white/10 overflow-hidden">
              <div className="h-full w-[85%] bg-cyan-400 rounded-full" />
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  {/* Services */}
  <section id="services" className="max-w-7xl mx-auto px-6 py-24">
    <div className="text-center mb-16">
      <p className="text-cyan-400 uppercase tracking-[0.3em] text-sm mb-4">
        Our Expertise
      </p>

      <h3 className="text-5xl font-black">Services We Offer</h3>
    </div>

    <div className="grid md:grid-cols-3 gap-8">
      {services.map((service, index) => (
        <div
          key={index}
          className="bg-white/5 border border-white/10 rounded-[2rem] p-8 backdrop-blur-xl hover:-translate-y-3 transition duration-300"
        >
          <div className="w-14 h-14 rounded-2xl bg-cyan-400/20 flex items-center justify-center mb-6 text-2xl">
            ✦
          </div>

          <h4 className="text-2xl font-bold mb-4">{service.title}</h4>

          <p className="text-gray-400 leading-relaxed">
            {service.description}
          </p>
        </div>
      ))}
    </div>
  </section>

  {/* Projects */}
  <section id="projects" className="bg-white/5 py-24 border-y border-white/10">
    <div className="max-w-7xl mx-auto px-6">
      <div className="flex flex-col md:flex-row items-center justify-between gap-8 mb-16">
        <div>
          <p className="text-cyan-400 uppercase tracking-[0.3em] text-sm mb-4">
            Portfolio
          </p>

          <h3 className="text-5xl font-black">Featured Projects</h3>
        </div>

        <button className="border border-white/20 px-6 py-3 rounded-full hover:bg-white/10 transition">
          See All Work
        </button>
      </div>

      <div className="grid md:grid-cols-3 gap-8">
        {projects.map((project, index) => (
          <div
            key={index}
            className="group bg-black/50 border border-white/10 rounded-[2rem] overflow-hidden hover:scale-[1.02] transition"
          >
            <div className="h-64 bg-gradient-to-br from-cyan-500/20 to-purple-500/20 flex items-center justify-center text-5xl font-black text-white/20">
              0{index + 1}
            </div>

            <div className="p-8">
              <p className="text-gray-400 text-sm mb-2">
                {project.category}
              </p>

              <h4 className="text-2xl font-bold mb-5">{project.name}</h4>

              <button className="text-cyan-400 hover:text-cyan-300 transition">
                View Case Study →
              </button>
            </div>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* Testimonials */}
  <section className="max-w-5xl mx-auto px-6 py-24 text-center">
    <p className="text-cyan-400 uppercase tracking-[0.3em] text-sm mb-5">
      Testimonials
    </p>

    <h3 className="text-5xl font-black mb-10">
      “One of the best digital agencies we’ve worked with.”
    </h3>

    <p className="text-gray-400 text-lg max-w-3xl mx-auto leading-relaxed">
      Their team completely transformed our online presence with a modern
      website and AI-powered customer system.
    </p>

    <div className="mt-10">
      <h4 className="font-bold text-xl">Michael Anderson</h4>
      <p className="text-gray-500">CEO, Nova Finance</p>
    </div>
  </section>

  {/* Contact */}
  <section
    id="contact"
    className="max-w-6xl mx-auto px-6 pb-24"
  >
    <div className="bg-gradient-to-br from-cyan-500/10 to-purple-500/10 border border-white/10 rounded-[3rem] p-10 md:p-16 backdrop-blur-xl">
      <div className="grid lg:grid-cols-2 gap-14 items-center">
        <div>
          <p className="text-cyan-400 uppercase tracking-[0.3em] text-sm mb-5">
            Let’s Work Together
          </p>

          <h3 className="text-5xl font-black leading-tight mb-6">
            Ready To Build Something Amazing?
          </h3>

          <p className="text-gray-400 text-lg leading-relaxed">
            Contact us today and let’s create a futuristic digital experience
            for your brand.
          </p>
        </div>

        <form className="space-y-5">
          <input
            type="text"
            placeholder="Your Name"
            className="w-full bg-black/40 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-cyan-400"
          />

          <input
            type="email"
            placeholder="Your Email"
            className="w-full bg-black/40 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-cyan-400"
          />

          <textarea
            rows="5"
            placeholder="Tell us about your project"
            className="w-full bg-black/40 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-cyan-400"
          />

          <button className="w-full bg-cyan-400 text-black py-4 rounded-2xl font-bold hover:scale-[1.02] transition">
            Send Message
          </button>
        </form>
      </div>
    </div>
  </section>

  {/* Footer */}
  <footer className="border-t border-white/10 py-8 text-center text-gray-500">
    © 2026 NEXORA. All rights reserved.
  </footer>
</div>

); }
