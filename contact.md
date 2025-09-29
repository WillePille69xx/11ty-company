---
layout: layout.html
---
<header class="contact-hero">
    <div class="contact-hero-content">
    </div>
<section class="contacts">
    <ul>
    {% for employe in employees.items %}
        <li>
            <h3>{{ employe.name }}</h3>
            <p>{{ employe.role }}</p>
            <p>{{ employe.email }}</p>
            <img src="/img/{{ employe.picture }}">
        </li>
    {% endfor %}
    </ul>
</section>
