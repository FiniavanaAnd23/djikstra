<template>
  <q-page class=" flex row " style="background-color: #344973">

    <div class="full-width column justify-center" style="height: 620px; ">
      <Panel class="row" style="width: 350px; padding: 10px; margin-left: 5px;" />
      <D3NetworkDijkstra
        style="width: 73%; padding-top: 170px; padding-right: 10px"
      />
    </div> 
    <Table style="width: 100%" />
  </q-page>
</template>

<script lang="ts">
import { defineComponent } from '@vue/composition-api';
import Panel from '../components/dijkstra/Panel.vue';
import D3NetworkDijkstra from '../components/dijkstra/Graph.vue';
import Table from '../components/dijkstra/Table.vue';

export default defineComponent({
  name: 'PageIndex',
  components: { Panel, D3NetworkDijkstra, Table }
});
</script>
