<template>
  <div class="q-pa-md" >
    <q-table
      title="Tableau de Dijkstra"
      :data="qTable.dataShow"
      :columns="columns"
      row-key="name"
      no-data-label="Ajouter des sommets pour commencer"
      class=" full-width"
      style=" min-height: 200px; color: #344973;"
      separator="cell"
      hide-bottom
      :rows-per-page-options="[30]"
    >
      <template v-slot:body="props">
        <q-tr :props="props" >
          <q-td
            v-for="(c, key) in props.cols"
            :key="key"
            :class="{ 'text-red': c.value.color }"
          >
            {{ !c.value.color ? c.value.val : '' }}

            <q-badge v-if="c.value.color" :color="c.value.color">
              {{ c.value.val }}
            </q-badge>
          </q-td>
        </q-tr>
      </template>
    </q-table>
  </div>
</template>

<script lang="ts">
import {
  computed,
  defineComponent,
  reactive,
  watch
} from '@vue/composition-api';
import { useGraph } from './useGraph';
import { qTable } from './table';

export default defineComponent({
  name: 'Table',
  data: () => {
    return {};
  },
  setup: () => {
    const { graph } = useGraph();

    const columns = computed(() => {
      const col = graph.nodes.map(node => {
        const col = { name: node.name, label: node.name, field: node.name };
        return col;
      });

      if (graph.nodes.length > 0)
        col.unshift({ name: 'round', label: 'Etapes', field: 'round' });
      return col;
    });

    watch(
      () => qTable.data,
      val => console.log({ val })
    );

    return {
      qTable,
      graph,
      columns
    };
  }
});
</script>