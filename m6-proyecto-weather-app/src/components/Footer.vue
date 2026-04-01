<script setup></script>


  <template>
    <div class="app-container" >
  <footer class="py-3 my-2 footer text-center" style="background-color: lightblue;"> 
  <ul class="nav flex-column flex-sm-row justify-content-center border-bottom pb-3 mb-3 navigation"> 
    <li class="nav-item navigation__item">
      <RouterLink :to="{ name: 'Home'}" class="nav-link px-4 text-dark">Inicio</RouterLink>
    </li>
    <!-- Agrega más <li> aquí y se alinearán solos -->
  </ul>
  <p class="text-black mb-0">© 2026 BOOTCAMP FRONT-END</p>
</footer>
</div>


</template>


<style scoped>
.footer {
  width: 100%;
  min-width: 960px;
  margin: 0 auto;
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
}

.footer .navigation {
  display: flex;
  justify-content: center;
  align-items: center;
}

.footer .navigation__item {
  color: #1978f5;
}

</style>