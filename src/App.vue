<script setup>
import { ref, computed } from 'vue'
import { spiritueux } from './data/spiritueux.js'

const ageVerifie = ref(false)
const filtreActif = ref('Tous')
const bouteilleSelectionnee = ref(null)

const categories = ['Tous', 'Aguardiente', 'Rhum', 'Tequila', 'Liqueur']

const catalogueFiltre = computed(() => {
  if (filtreActif.value === 'Tous') return spiritueux
  return spiritueux.filter(item => item.categorie === filtreActif.value)
})
</script>

<template>
  <!-- Modale de vérification d'âge obligatoire -->
  <div v-if="!ageVerifie" class="age-gate">
    <div class="age-card">
      <span class="badge-gold">CATALOGUE PRIVÉ</span>
      <h1>Bienvenue</h1>
      <p>Ce site présente une sélection de spiritueux d'Amérique Latine à titre purement informatif (aucune vente en ligne).</p>
      <p class="question">Avez-vous l'âge légal pour consulter des contenus liés à l'alcool dans votre pays ?</p>
      <button @click="ageVerifie = true" class="btn-primary">Oui, j'ai l'âge légal</button>
    </div>
  </div>

  <!-- Site Vitrine -->
  <div v-else class="app-container">
    <header class="hero">
      <span class="subtitle">COLLECTION & SAVOIR-FAIRE</span>
      <h1>Spiritueux d'Amérique Latine</h1>
      <p>Découvrez notre sélection de rhums, tequilas, aguardientes et liqueurs traditionnelles.</p>
    </header>

    <!-- Filtres défilables sur mobile -->
    <nav class="filters" aria-label="Filtrer par catégorie">
      <button
        v-for="cat in categories"
        :key="cat"
        :class="['filter-btn', { active: filtreActif === cat }]"
        @click="filtreActif = cat"
      >
        {{ cat }}
      </button>
    </nav>

    <!-- Grille Responsive -->
    <main class="grid">
      <article
        v-for="item in catalogueFiltre"
        :key="item.id"
        class="card"
        @click="bouteilleSelectionnee = item"
      >
        <div class="img-wrapper">
          <img :src="item.image" :alt="item.nom" loading="lazy" />
          <span class="country-tag">{{ item.pays }}</span>
        </div>
        <div class="card-body">
          <span class="cat-label">{{ item.categorie }} • {{ item.degre }}</span>
          <h2>{{ item.nom }}</h2>
          <p class="sub">{{ item.sousTitre }}</p>
          <span class="details-link">Voir la fiche →</span>
        </div>
      </article>
    </main>

    <!-- Modale Fiche Produit (sans prix) -->
    <div v-if="bouteilleSelectionnee" class="modal-backdrop" @click.self="bouteilleSelectionnee = null">
      <div class="modal-content">
        <button class="close-btn" @click="bouteilleSelectionnee = null" aria-label="Fermer">✕</button>
        <div class="modal-grid">
          <div class="modal-img">
            <img :src="bouteilleSelectionnee.image" :alt="bouteilleSelectionnee.nom" />
          </div>
          <div class="modal-info">
            <span class="badge-gold">{{ bouteilleSelectionnee.pays }} — {{ bouteilleSelectionnee.categorie }}</span>
            <h2>{{ bouteilleSelectionnee.nom }}</h2>
            <h3>{{ bouteilleSelectionnee.sousTitre }}</h3>
            <p class="desc">{{ bouteilleSelectionnee.description }}</p>
            <ul class="specs">
              <li><strong>Degré :</strong> {{ bouteilleSelectionnee.degre }}</li>
              <li><strong>Contenance :</strong> {{ bouteilleSelectionnee.volume }}</li>
              <li><strong>Disponibilité :</strong> Présentation catalogue uniquement</li>
            </ul>
          </div>
        </div>
      </div>
    </div>

    <footer class="footer">
      <p>Site vitrine informatif — Aucune transaction commerciale en ligne.</p>
      <p class="legal">L'abus d'alcool est dangereux pour la santé, à consommer avec modération.</p>
    </footer>
  </div>
</template>
