<script>
  export let value = 0;
</script>

<div 
  class="bar"
  style="height: {value * 2}px"
  title={value.toString()}
></div>

<style>
  .bar {
    width: 40px;
    background: steelblue;
    cursor: pointer;
  }

  .bar:hover {
    background: orange;
  }
</style>