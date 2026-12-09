---
layout: page
title: courses
permalink: /courses/
description:
nav: true
nav_order: 4
---

{% include bib_search.liquid %}

<div class="publications coursework-list">

  {% assign year_groups = site.data.courses | group_by: "year" | sort: "name" | reverse %}

  {% for year_group in year_groups %}

    <h2 class="bibliography">{{ year_group.name }}</h2>

    <ol class="bibliography">

      {% for course in year_group.items %}

        <li>
          <div class="row course-entry">

            <!-- Discipline badge -->
            <div class="col-3 col-sm-2 abbr">
              <abbr class="badge rounded w-100">
                {{ course.category }}
              </abbr>
            </div>

            <!-- Course details -->
            <div class="col-9 col-sm-10">

              <div class="title">
                {{ course.title }}
              </div>

              {% if course.subtitle and course.subtitle != empty %}
                <div class="author">
                  {{ course.subtitle }}
                </div>
              {% endif %}

              {% if course.additional_info and course.additional_info != empty %}
                <div class="periodical">
                  {{ course.additional_info }}
                </div>
              {% endif %}

              <!-- Optional resource buttons -->
              {% if course.resources and course.resources.size > 0 %}

                <div class="links course-links">

                  {% for resource in course.resources %}

                    {% assign url = resource.url %}

                    {% unless url contains '://' %}
                      {% assign url = url | relative_url %}
                    {% endunless %}

                    <a href="{{ url }}"
                       class="btn btn-sm z-depth-0">
                      {{ resource.label }}
                    </a>

                  {% endfor %}

                </div>

              {% endif %}

            </div>

          </div>
        </li>

      {% endfor %}

    </ol>

  {% endfor %}

</div>
