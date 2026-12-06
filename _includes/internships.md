<h2 id="internships" style="margin: 2px 0px 10px;">💻 Internships</h2>

<div class="education">
<ol class="bibliography" style="list-style: none; padding-left: 0;">

{% for job in site.data.internships.internships %}

<li>
  <div class="pub-row">
    <div class="col-sm-3 abbr" style="position: relative;padding-right: 0px;padding-left: 15px;">
      {% if job.logo %}
      <img src="{{ job.logo }}" style="width: 60px; height: auto; border-radius: 12px;">
      {% endif %}
    </div>
    <div class="col-sm-9" style="position: relative;padding-right: 15px; padding-left: 20px;">
      <div style="display:flex; justify-content:space-between; align-items:baseline;">
        <div class="title"><strong>{{ job.name }}</strong>{% if job.team %}, {{ job.team }}{% endif %}</div>
        <div style="font-style: italic; white-space: nowrap;">{{ job.date }}</div>
      </div>
      <div class="author">{{ job.position }}{% if job.mentor %} · Mentor: {% if job.mentor_link %}<a href="{{ job.mentor_link }}" target="_blank" rel="noopener">{{ job.mentor }}</a>{% else %}{{ job.mentor }}{% endif %}{% endif %}</div>
      {% if job.desc %}
      <ul style="margin: 4px 0 0; padding-left: 18px;">
        {% for d in job.desc %}<li>{{ d }}</li>
        {% endfor %}
      </ul>
      {% endif %}
    </div>
  </div>
</li>

<br>

{% endfor %}

</ol>
</div>
