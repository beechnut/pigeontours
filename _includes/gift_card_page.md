<div class="container" markdown="1">

<section markdown="1">
# {{ page.city | capitalize }} gift cards
</section>

<div class="grid">
<div markdown="1">
There are two ways to select a gift card amount.

Click "Select product", pick a tour, and enter the number of tickets. This method fills in the amount automatically.

Or, type in an amount directly.
</div>

<div>
<script src="https://assets.ticketinghub.com/checkout.js" data-widget="{{ page.widget_id }}" data-no-minify="1"></script>
</div>

</div>

<section>
  <h2>Gift card designs</h2>
  <p>Choose from three gift card designs.</p>
  <p>For printing, download the PDF, and fill in the gift card amount and redemption code from your confirmation email.</p>
  <p>For sending by email, download the image and include it with the gift card code.</p>
  <div class="grid">
    {% assign designs = "standard,wintry,sunburst" | split: "," %}
    {% for design in designs %}
      {% assign filebase = page.cc | upcase | append: " " | append:design %}
    <article>
      <header>{{ design | capitalize }} design</header>
      {% assign img_name = "gift-" | append: page.cc | append: "-" | append: design %}
      {% include img.html name=img_name %}
      <footer>
        <a href="/assets/images/gift/{{ filebase }}.pdf" download="pigeon-tours-gift-card-print-{{ design }}">
          Download PDF
        </a>
        <a href="/assets/images/gift/{{ filebase }}.jpg" download="pigeon-tours-gift-card-send-{{ design }}">
          Download image
        </a>
      </footer>
    </article>
    {% endfor %}
  </div>
</section>

</div>
