---
layout: about
title: About
permalink: /
subtitle: >-
  <strong style="font-weight: 700;">PhD Student</strong> @ <a href="https://www.princeton.edu/">Princeton University</a> | <a href="https://aos.princeton.edu/">Atmospheric and Oceanic Sciences Program</a>

profile:
  align: right
  image: yifan-li.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <div style="container-type: inline-size;"><p style="font-size: min(1em, 3.8cqw);">
    Room 318A<br>
    <span style="white-space: nowrap;">NOAA Geophysical Fluid Dynamics Laboratory</span><br>
    201 Forrestal Rd.<br>
    Princeton, NJ 08540</p></div>

selected_papers: false
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # News is rendered below the biography with a custom heading
  limit: 5 # Number of news items to show on the homepage


# latest_posts:
#   enabled: true
#   scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
#   limit: 3 # leave blank to include all the blog posts
---

<style>
  #biography {
    clear: both;
  }

  @media (min-width: 576px) {
    #biography {
      clear: none;
      display: flow-root;
    }
  }
</style>

<div id="biography" markdown="1">

I am a third-year Ph.D. student in the Atmospheric and Oceanic Sciences (AOS) Program at Princeton University. I have been advised by the late [Prof. Larry Horowitz](https://www.gfdl.noaa.gov/larry-horowitz-research/) (Princeton AOS / NOAA GFDL), [Dr. Meiyun Lin](https://www.gfdl.noaa.gov/meiyun-lin-homepage/) (NOAA GFDL), [Dr. Vaishali Naik](https://www.gfdl.noaa.gov/vaishali-naik-s-homepage/) (NOAA GFDL), and [Prof. Stephan Fueglistaler](https://geosciences.princeton.edu/people/stephan-fueglistaler) (Princeton AOS). My research interests include atmospheric chemistry and air pollution.

I received dual Bachelor of Science degrees in Atmospheric Sciences from the [University of Reading](https://www.reading.ac.uk/meteorology/) (UoR, UK) and [Nanjing University of Information Science and Technology](https://www.reading.ac.uk/about/nuist.aspx) (NUIST, China), graduating with [First-Class Honours](https://studyabroad.reading.ac.uk/incoming/grade-system/). During my undergraduate studies, I was advised by [Prof. Jian Cao](https://www.researchgate.net/profile/Jian-Cao-23) (NUIST) and [Dr. Xiaomeng Shen](https://www.researchgate.net/profile/Xiaocen-Shen) (UoR). I was also a visiting student in the [Atmospheric Composition and Air Quality Group](https://maraisresearchgroup.co.uk/people.html?utm_source=chatgpt.com) at University College London (UCL) during the summer of 2022, under the supervision of [Prof. Eloise Marais](https://profiles.ucl.ac.uk/77783-eloise-marais?utm_source=chatgpt.com).

Outside of research, I enjoy playing basketball, tennis, and [chess](https://www.chess.com/member/evan000024).

</div>

<h2 id="news-heading" style="clear: both;"><a href="{{ '/news/' | relative_url }}" style="color: inherit;"><strong>News</strong></a></h2>

{% assign latest_news = site.news | sort: 'date' | reverse %}
{% if latest_news.size > 0 %}

<div class="table-responsive">
  <table class="table table-sm table-borderless" aria-labelledby="news-heading" style="color: var(--global-text-color);">
    <tbody>
      {% for item in latest_news limit: page.announcements.limit %}
        <tr>
          <th scope="row" style="width: 1%; white-space: nowrap; padding-right: 1rem;">
            <time datetime="{{ item.date | date: '%Y-%m-%d' }}">{{ item.date | date: '%b %-d, %Y' }}</time>
          </th>
          <td>
            {% if item.inline %}
              {{ item.content | remove: '<p>' | remove: '</p>' | emojify }}
            {% else %}
              <a class="news-title" href="{{ item.url | relative_url }}">{{ item.title }}</a>
            {% endif %}
          </td>
        </tr>
      {% endfor %}
    </tbody>
  </table>
</div>
{% else %}
No news so far.
{% endif %}

<h2 style="clear: both;"><strong>Selected Awards &amp; Recognition</strong></h2>

<div class="table-responsive">
  <table class="table table-sm table-borderless" aria-label="Selected awards and recognition">
    <tbody>
      <tr>
        <th scope="row" style="white-space: nowrap;">Oct&nbsp;2026</th>
        <td>Student Grant (<strong style="font-weight: 700;">$2,200</strong>) from the Colorado Air Quality Enterprise (IMW Ozone Exchange)</td>
      </tr>
      <tr>
        <th scope="row" style="white-space: nowrap;">Jul&nbsp;2024</th>
        <td>
          <a href="https://studyabroad.reading.ac.uk/incoming/grade-system/">First Class Honours</a> awarded from the
          <strong style="font-weight: 700;">University of Reading</strong>
        </td>
      </tr>
      <tr>
        <th scope="row" style="width: 20%; white-space: nowrap;">Jun&nbsp;2024</th>
        <td style="white-space: nowrap;">
          <a href="https://mp.weixin.qq.com/s/obf6gDEYK-1H8tNYYLlKGg">Outstanding Graduate</a>
          (<strong style="font-weight: 700;">5 out of 340</strong> at Academy /
          <strong style="font-weight: 700;">1 out of 43</strong> at Department)
        </td>
      </tr>
      <tr>
        <th scope="row" style="white-space: nowrap;">Oct.&nbsp;2021, 2022, 2023; Jun&nbsp;2024</th>
        <td>First Class NUIST Scholarship (<strong style="font-weight: 700;">Top 5%</strong>)</td>
      </tr>
      <tr>
        <th scope="row" style="white-space: nowrap;">Oct.&nbsp;2021, 2022, 2023</th>
        <td>NUIST Merit Student Honour (<strong style="font-weight: 700;">Top 5%</strong>)</td>
      </tr>
    </tbody>
  </table>
</div>
