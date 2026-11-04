---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

## Alphabetic list of co-authors

<div class="coauthor-scroll">

  <table class="coauthor-table">
    <thead>
      <tr>
        <th>Last name</th>
        <th>First names and initials</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>Brughmans</td><td>Nicolas</td></tr>
      <tr><td>Claes</td><td>Niels</td></tr>
      <tr><td>De Vadder</td><td>Joeri</td></tr>
      <tr><td>Goedbloed</td><td>Hans (J.P.)</td></tr>
      <tr><td>Kelly</td><td>Adrian</td></tr>
      <tr><td>Keppens</td><td>Rony</td></tr>
      <tr><td>Kuczyński</td><td>Michał D.</td></tr>
      <tr><td>Russell</td><td>Alexander J.B.</td></tr>
      <tr><td>Sen</td><td>Samrat</td></tr>
      <tr><td>Sorokina</td><td>Daria</td></tr>
      <tr><td>Van Doorsselaere</td><td>Tom</td></tr>
    </tbody>
  </table>

</div>

## List of publications
Click a title to see the abstract and any errata.

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

{% include base_path %}

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
