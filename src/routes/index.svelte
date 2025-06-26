<script>
  import { onMount } from "svelte";
  // import two components
  import Game from "$lib/Game.svelte";
  import GameSearch from "$lib/GameSearch.svelte";
  // create a variable to store games
  let games = [];

  // run onMount function when the website runs
  onMount(() => {
  // call back the function getGame()
    getGame();
  });
  /*
   Grab games from API
   */
  //create a function
  async function getGame(){
    fetch('https://www.cheapshark.com/api/1.0/deals?storeID=1&upperPrice=15')
    .then(resp => resp.json())
    .then(data => (games = data));
  }

</script>

<main>

  <!-- import tag here -->
  <GameSearch />

  <!-- create if-else statement -->
  {#if games}
  <ul class="gameTitleList">
    {#each games as gameTitle}
      <li>
        <Game gameTitle={gameTitle.title} gameImage={gameTitle.thumb} 
              gamePrice={gameTitle.salePrice} gameRating={gameTitle.steamRatingText}/>

      </li>
    {/each}
  </ul>
  {/if}
  
</main>

<style>
  @import
  url("https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css");
  
  .gameTitleList {
    display: flex;
    flex-flow: wrap;
    list-style: none;
    margin: 0;
    padding: 0;
    background-image: url("https://i.redd.it/fwixewsnkmq81.jpg")
  }
  .gameTitleList li {
    width: 180px;
    margin: 0 auto;
    float: none;
    
  }
</style>


