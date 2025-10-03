<template>
  <!-- My Projects -->
  <div class="container-fluid py-4" id="projects">
    <h1 class="text-center border border-dark">Featured Projects</h1>

    <div class="row justify-content-center py-5">
      <div
        v-for="project in projects"
        :key="project.id"
        :id="generateId(project.title)"
        class="proj col-12 col-md-4 mb-4"
      >
        <div class="card h-100 text-center">
          <img :src="project.image" :alt="project.title" class="card-img-top" />
          <div class="card-body">
            <h5 class="card-title">{{ project.title }}</h5>
            <p class="card-text">{{ project.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import projects from '@/data/projects.json';

function generateId(title) {
  return title
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/(^-|-$)/g, '');
}
</script>
