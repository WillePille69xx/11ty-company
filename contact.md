---
layout: layout.html
---

<header class="contact-hero">
    <div class="contact-hero-content">
        <h1>Contact Our Team</h1>
        <p>Reach out to the masterminds behind The Black Box</p>
    </div>
</header>

<section class="contacts">
    <ul>
        {% for employe in employees.items %}
        <li class="contact-card">
            <div class="contact-info">
                <h3>{{ employe.name }}</h3>
                <p class="role">{{ employe.role }}</p>
                <p class="email">{{ employe.email }}</p>
            </div>
            <div class="contact-img">
                <img src="/img/{{ employe.picture }}" alt="{{ employe.name }}">
            </div>
        </li>
        {% endfor %}
    </ul>
</section>
