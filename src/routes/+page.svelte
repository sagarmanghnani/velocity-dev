<script lang="ts">
    import { onMount } from "svelte";

    onMount(() => {
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach((anchor) => {
            anchor.addEventListener("click", function (e) {
                e.preventDefault();
                const href = this.getAttribute("href");
                if (href) {
                    const target = document.querySelector(href);
                    if (target) {
                        target.scrollIntoView({
                            behavior: "smooth",
                            block: "start",
                        });
                    }
                }
            });
        });

        // Add animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: "0px 0px -100px 0px",
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach((entry) => {
                if (entry.isIntersecting) {
                    // @ts-ignore
                    entry.target.style.opacity = "1";
                    // @ts-ignore
                    entry.target.style.transform = "translateY(0)";
                }
            });
        }, observerOptions);

        document
            .querySelectorAll(".service-card, .showcase-item")
            .forEach((el) => {
                // @ts-ignore
                el.style.opacity = "0";
                // @ts-ignore
                el.style.transform = "translateY(30px)";
                // @ts-ignore
                el.style.transition = "all 0.6s ease-out";
                observer.observe(el);
            });
    });
</script>

<div class="bg-gradient"></div>

<!-- Navigation -->
<nav>
    <div class="logo">
        VelocityDev
        <span class="logo-tagline">// Fast. Beautiful. Effective.</span>
    </div>
    <div class="nav-links">
        <a href="#services">Services</a>
        <a href="#showcase">Showcase</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<!-- Hero Section -->
<section class="hero">
    <div class="hero-content">
        <div class="hero-label">Frontend Developer & Performance Expert</div>
        <h1>Fast, Beautiful, Effective</h1>
        <p class="hero-subtitle">
            7 Years Experience • Now Available for Freelance
        </p>
        <p class="hero-description">
            I don't just build websites—I build FAST websites. Specializing in
            performance optimization, modern web development, and creating
            digital experiences that convert. Let's make your web presence
            blazing fast.
        </p>
        <div class="cta-buttons">
            <a href="#contact" class="btn btn-primary">Let's Work Together</a>
            <a href="#services" class="btn btn-secondary">View Services</a>
        </div>
    </div>
    <div class="scroll-indicator"></div>
</section>

<!-- Services Section -->
<section id="services" class="services">
    <h2 class="section-title">What I Offer</h2>
    <p class="section-subtitle">
        Premium frontend solutions tailored to your needs
    </p>

    <div class="services-grid">
        <div class="service-card">
            <div class="service-icon">⚡</div>
            <h3>Performance Optimization</h3>
            <p>
                Is your website slow? I identify and fix performance
                bottlenecks, optimize loading times, and improve Core Web
                Vitals. Get measurable speed improvements that boost conversions
                and SEO.
            </p>
        </div>

        <div class="service-card">
            <div class="service-icon">🌐</div>
            <h3>Website Development</h3>
            <p>
                Custom, responsive websites built with modern frameworks. From
                business sites to personal portfolios, I create fast,
                accessible, and beautiful web experiences.
            </p>
        </div>

        <div class="service-card">
            <div class="service-icon">🚀</div>
            <h3>Landing Pages</h3>
            <p>
                High-converting landing pages optimized for speed and user
                experience. Perfect for product launches, marketing campaigns,
                and lead generation.
            </p>
        </div>

        <div class="service-card">
            <div class="service-icon">📱</div>
            <h3>Web Applications</h3>
            <p>
                Interactive web apps with seamless UX. Built with React, Vue, or
                vanilla JavaScript—whatever fits your needs best.
            </p>
        </div>
    </div>
</section>

<!-- Showcase Section -->
<section id="showcase" class="showcase">
    <div class="showcase-content">
        <h2 class="section-title">Featured Work</h2>
        <p class="section-subtitle">Real projects, real results</p>

        <div class="showcase-grid">
            <!-- svelte-ignore a11y_click_events_have_key_events -->
            <!-- svelte-ignore a11y_no_static_element_interactions -->
            <div
                class="showcase-item"
                onclick={() =>
                    window.open(
                        "https://performance-optimiser.vercel.app/",
                        "_blank",
                    )}
                style="cursor: pointer;"
            >
                <div
                    class="showcase-image"
                    style="background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%); display: flex; align-items: center; justify-content: center; font-family: 'Syne', sans-serif; font-size: 3rem; color: #FBBF24; font-weight: 800; text-shadow: 0 0 20px rgba(251, 191, 36, 0.5);"
                >
                    ⚡
                </div>
                <div class="showcase-overlay">
                    <h3 class="showcase-title">Performance Optimizer</h3>
                    <p class="showcase-desc">
                        A comprehensive service landing page for web performance
                        optimization. Features modern design, clear value
                        proposition, and conversion-focused layout.
                    </p>
                    <div class="showcase-tags">
                        <span class="tag">Live Project</span>
                        <span class="tag">Landing Page</span>
                        <span class="tag">Responsive</span>
                    </div>
                </div>
            </div>

            <div
                class="showcase-item"
                style="opacity: 0.6; cursor: default; border-style: dashed;"
            >
                <div
                    class="showcase-image"
                    style="background: linear-gradient(135deg, rgba(99, 102, 241, 0.3) 0%, rgba(168, 85, 247, 0.3) 100%); display: flex; align-items: center; justify-content: center; font-family: 'Syne', sans-serif; font-size: 3rem; color: rgba(255, 255, 255, 0.5); font-weight: 800;"
                >
                    ?
                </div>
                <div class="showcase-overlay">
                    <h3 class="showcase-title">Your Project Could Be Here</h3>
                    <p class="showcase-desc">
                        I'm currently taking on new clients and building my
                        freelance portfolio. Let's create something amazing
                        together.
                    </p>
                    <div class="showcase-tags">
                        <span
                            class="tag"
                            style="background: rgba(251, 191, 36, 0.2); border-color: var(--accent); color: var(--accent);"
                            >Available</span
                        >
                    </div>
                </div>
            </div>

            <div
                class="showcase-item"
                style="opacity: 0.6; cursor: default; border-style: dashed;"
            >
                <div
                    class="showcase-image"
                    style="background: linear-gradient(135deg, rgba(251, 191, 36, 0.3) 0%, rgba(248, 113, 113, 0.3) 100%); display: flex; align-items: center; justify-content: center; font-family: 'Syne', sans-serif; font-size: 3rem; color: rgba(255, 255, 255, 0.5); font-weight: 800;"
                >
                    ?
                </div>
                <div class="showcase-overlay">
                    <h3 class="showcase-title">Your Project Could Be Here</h3>
                    <p class="showcase-desc">
                        Whether it's a business website, landing page, or web
                        app—I'm ready to bring your vision to life with clean
                        code and modern design.
                    </p>
                    <div class="showcase-tags">
                        <span
                            class="tag"
                            style="background: rgba(251, 191, 36, 0.2); border-color: var(--accent); color: var(--accent);"
                            >Available</span
                        >
                    </div>
                </div>
            </div>
        </div>

        <div style="text-align: center; margin-top: 3rem;">
            <p
                style="color: var(--gray); font-size: 1rem; margin-bottom: 1.5rem;"
            >
                🚀 Building my freelance portfolio with quality projects. <strong
                    style="color: var(--primary);"
                    >Special rates for early clients!</strong
                >
            </p>
            <a href="#contact" class="btn btn-primary">Start Your Project</a>
        </div>
    </div>
</section>

<!-- Contact Section -->
<section id="contact" class="contact">
    <div class="contact-content">
        <h2 class="section-title">Let's Build Something Great</h2>
        <p class="section-subtitle">
            Have a project in mind? I'm ready to make it happen.
        </p>

        <div class="availability-note">Available for New Projects</div>

        <div class="contact-methods">
            <a href="mailto:sagarmanghnani@gmail.com" class="contact-item">
                <span class="contact-icon">📧</span>
                <span>sagarmanghnani@gmail.com</span>
            </a>
            <a
                href="https://wa.me/919461031061"
                class="contact-item"
                target="_blank"
            >
                <span class="contact-icon">💬</span>
                <span>+91 9461031061</span>
            </a>
        </div>
    </div>
</section>

<!-- Footer -->
<footer>
    <p>&copy; 2026 VelocityDev. All rights reserved.</p>
</footer>

<!-- WhatsApp Floating Button -->
<a
    href="https://wa.me/919461031061"
    class="whatsapp-float"
    target="_blank"
    aria-label="Contact on WhatsApp"
>
    <svg viewBox="0 0 32 32" xmlns="http://www.w3.org/2000/svg">
        <path
            d="M16 0c-8.837 0-16 7.163-16 16 0 2.825 0.737 5.607 2.137 8.048l-2.137 7.952 8.188-2.113c2.343 1.287 5.017 1.963 7.812 1.963 8.837 0 16-7.163 16-16s-7.163-16-16-16zM16 29.25c-2.444 0-4.819-0.662-6.912-1.912l-0.513-0.3-5.044 1.3 1.325-4.931-0.325-0.531c-1.362-2.231-2.081-4.781-2.081-7.375 0-7.794 6.344-14.138 14.138-14.138s14.138 6.344 14.138 14.138-6.344 14.138-14.138 14.138zM22.894 19.569c-0.406-0.2-2.394-1.181-2.769-1.319-0.375-0.137-0.65-0.2-0.919 0.2s-1.056 1.319-1.294 1.594c-0.238 0.275-0.475 0.313-0.881 0.112s-1.719-0.637-3.275-2.025c-1.213-1.081-2.031-2.419-2.269-2.825s-0.025-0.619 0.175-0.819c0.181-0.181 0.406-0.469 0.606-0.706s0.269-0.406 0.406-0.681c0.137-0.275 0.069-0.519-0.031-0.719s-0.919-2.206-1.256-3.025c-0.331-0.8-0.669-0.694-0.919-0.706-0.238-0.012-0.512-0.012-0.787-0.012s-0.719 0.1-1.094 0.5-1.438 1.406-1.438 3.425 1.475 3.969 1.675 4.244c0.2 0.275 2.831 4.331 6.863 6.075 0.962 0.412 1.713 0.662 2.3 0.85 0.969 0.306 1.85 0.262 2.544 0.162 0.781-0.119 2.394-0.975 2.731-1.919s0.337-1.756 0.237-1.919c-0.1-0.162-0.375-0.262-0.781-0.462z"
        />
    </svg>
</a>
