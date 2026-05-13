export default function ModernWebsiteTemplate() { return ( <div className="min-h-screen bg-gray-950 text-white font-sans"> {/* Navbar */} <header className="flex items-center justify-between px-8 py-5 border-b border-gray-800 sticky top-0 bg-gray-950/90 backdrop-blur z-50"> <h1 className="text-2xl font-bold tracking-wide">YourBrand</h1>

<nav className="hidden md:flex gap-8 text-sm text-gray-300">
      <a href="#home" className="hover:text-white transition">Home</a>
      <a href="#about" className="hover:text-white transition">About</a>
      <a href="#services" className="hover:text-white transition">Services</a>
      <a href="#contact" className="hover:text-white transition">Contact</a>
    </nav>

    <button className="bg-white text-black px-5 py-2 rounded-2xl font-medium hover:scale-105 transition">
      Get Started
    </button>
  </header>

  {/* Hero Section */}
  <section
    id="home"
    className="flex flex-col items-center justify-center text-center px-6 py-32"
  >
    <p className="uppercase tracking-[0.3em] text-sm text-gray-400 mb-4">
      Build Your Digital Presence
    </p>

    <h2 className="text-5xl md:text-7xl font-extrabold leading-tight max-w-5xl">
      Create A Stunning Website For Your Brand
    </h2>

    <p className="mt-6 text-gray-400 text-lg max-w-2xl leading-relaxed">
      This responsive website template is modern, fast, and fully customizable.
      You can use it for a business, portfolio, agency, YouTube channel,
      personal brand, or startup.
    </p>

    <div className="flex flex-wrap gap-4 mt-10 justify-center">
      <button className="bg-white text-black px-7 py-3 rounded-2xl font-semibold hover:scale-105 transition">
        Explore More
      </button>

      <button className="border border-gray-700 px-7 py-3 rounded-2xl hover:bg-gray-900 transition">
        Watch Demo
      </button>
    </div>
  </section>

  {/* About Section */}
  <section
    id="about"
    className="grid md:grid-cols-2 gap-10 items-center px-8 md:px-20 py-24"
  >
    <div>
      <h3 className="text-4xl font-bold mb-6">About Your Website</h3>

      <p className="text-gray-400 leading-relaxed mb-6">
        This section can describe your company, your YouTube brand, your
        business services, or your personal story. Everything here is easy
        to edit.
      </p>

      <p className="text-gray-400 leading-relaxed">
        Replace the text, colors, images, and buttons with your own content
        to create a fully personalized experience.
      </p>
    </div>

    <div className="bg-gradient-to-br from-gray-800 to-gray-900 rounded-3xl h-[350px] flex items-center justify-center shadow-2xl border border-gray-800">
      <p className="text-gray-500 text-lg">Add Your Image Here</p>
    </div>
  </section>

  {/* Services Section */}
  <section id="services" className="px-8 md:px-20 py-24 bg-gray-900">
    <div className="text-center mb-16">
      <h3 className="text-4xl font-bold">Our Services</h3>
      <p className="text-gray-400 mt-4 max-w-2xl mx-auto">
        Highlight your main services or features here.
      </p>
    </div>

    <div className="grid md:grid-cols-3 gap-8">
      {[
        {
          title: "Web Design",
          description:
            "Beautiful and responsive website designs tailored to your brand.",
        },
        {
          title: "Branding",
          description:
            "Develop a strong online identity with professional visuals.",
        },
        {
          title: "Marketing",
          description:
            "Grow your audience and attract more customers online.",
        },
      ].map((service, index) => (
        <div
          key={index}
          className="bg-gray-950 border border-gray-800 rounded-3xl p-8 hover:-translate-y-2 transition"
        >
          <h4 className="text-2xl font-semibold mb-4">{service.title}</h4>
          <p className="text-gray-400 leading-relaxed">
            {service.description}
          </p>
        </div>
      ))}
    </div>
  </section>

  {/* CTA Section */}
  <section className="px-8 md:px-20 py-24 text-center">
    <div className="max-w-4xl mx-auto bg-gradient-to-r from-gray-800 to-gray-900 rounded-[2rem] p-12 border border-gray-800 shadow-2xl">
      <h3 className="text-4xl font-bold mb-6">
        Ready To Launch Your Website?
      </h3>

      <p className="text-gray-400 mb-8 text-lg leading-relaxed">
        Customize this template and publish your own modern website in just
        a few steps.
      </p>

      <button className="bg-white text-black px-8 py-4 rounded-2xl font-semibold hover:scale-105 transition">
        Start Building
      </button>
    </div>
  </section>

  {/* Contact Section */}
  <section id="contact" className="px-8 md:px-20 py-24 bg-gray-900">
    <div className="max-w-3xl mx-auto text-center">
      <h3 className="text-4xl font-bold mb-6">Contact Us</h3>
      <p className="text-gray-400 mb-10">
        Add your email, phone number, or social media links here.
      </p>

      <form className="grid gap-6">
        <input
          type="text"
          placeholder="Your Name"
          className="bg-gray-950 border border-gray-800 rounded-2xl px-5 py-4 outline-none focus:border-white"
        />

        <input
          type="email"
          placeholder="Your Email"
          className="bg-gray-950 border border-gray-800 rounded-2xl px-5 py-4 outline-none focus:border-white"
        />

        <textarea
          rows="5"
          placeholder="Your Message"
          className="bg-gray-950 border border-gray-800 rounded-2xl px-5 py-4 outline-none focus:border-white"
        />

        <button className="bg-white text-black px-6 py-4 rounded-2xl font-semibold hover:scale-105 transition">
          Send Message
        </button>
      </form>
    </div>
  </section>

  {/* Footer */}
  <footer className="border-t border-gray-800 py-8 text-center text-gray-500 text-sm">
    © 2026 YourBrand. All rights reserved.
  </footer>
</div>

); }
