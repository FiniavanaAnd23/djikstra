<template>
  <div>
    <q-card style="max-height: 700px; width: 100%; margin-top: 19px;">
      <q-card-section>
        <label class=" full-width text-center" style="color: #344973;">
         <strong>Manipulation: {{ saveLabel }} </strong> 
        </label>
        <!-- <q-btn-group push class="full-width  q-ma-sm">
          <q-btn
            no
            dense
            class="full-width"
            no-caps
            push
            @click="() => btnSave('save1')"
            label="Enregistrement 1"
            icon="save_alt"
            text-color="primary"
          />
          <q-separator vertical />
          <q-btn
            dense
            class="full-width"
            push
            @click="() => btnLoad('save1')"
            no-caps
            label="Charger 1"
            icon="refresh"
            text-color="primary"
          />
        </q-btn-group>

        <q-btn-group push class="full-width  q-ma-sm">
          <q-btn
            no
            dense
            class="full-width"
            no-caps
            push
            @click="() => btnSave('save2')"
            label="Enregistrement 2"
            icon="save_alt"
            text-color="primary"
          />
          <q-separator vertical />
          <q-btn
            dense
            class="full-width"
            push
            @click="() => btnLoad('save2')"
            no-caps
            label="Charger 2"
            icon="refresh"
            text-color="primary"
          />
        </q-btn-group>

        <q-btn-group push class="full-width  q-ma-sm">
          <q-btn
            no
            dense
            class="full-width"
            no-caps
            push
            @click="() => btnSave('save3')"
            label="Enregistrement 3"
            icon="save_alt"
            text-color="primary"
          />
          <q-separator vertical />
          <q-btn
            dense
            class="full-width"
            push
            @click="() => btnLoad('save3')"
            no-caps
            label="Charger 3"
            icon="refresh"
            text-color="primary"
          />
        </q-btn-group> -->

        <q-separator class=" full-width" spaced color="grey" />
        <label style="color: #344973;"><strong> Taille des noeuds:</strong> </label>
        <q-slider
          v-model="graph.nodeSize"
          :min="1"
          :max="25"
          :step="1"
          label
          label-always
          color="secondary"
        />
      </q-card-section>

      <q-card-section class="q-pa-md">
        <label v-if="graph.selectedEdge != null" style="color: #344973;"> Mise à jour arc </label>
        <label v-else style="color: #344973;"><strong> Ajout arc: </strong> </label>
        <q-input
          :disable="graph.selectedNodes.length < 2 && !graph.selectedEdge"
          dense
          type="number"
     
          v-model="arc"
          :label="
            graph.selectedEdge == null || arc == ''
              ? 'Coût du nouvel arc'
              : 'Ajuster coût de l\'arc'
          "
        />
      </q-card-section>

      <q-separator />

      <q-card-actions class="flex justify-center">
        <q-btn-group push class="full-width q-ma-sm">
          <q-btn
            dense
            :disable="graph.selectedEdge != null"
            push
            icon="add_circle"
            text-color="primary"
            label="Ajout Sommet"
            no-caps
            @click="handleAddNode"
            class="full-width"
          />
          <q-separator vertical />
          <q-btn
            dense
            no-caps
            :disable="graph.selectedNodes.length < 2 && !graph.selectedEdge"
            class=" full-width"
            push
            :icon="!graph.selectedEdge ? 'add_circle' : 'border_color'"
            text-color="primary"
            label="Ajout Arc"
            @click="
              () => (!graph.selectedEdge ? handleAddEdge() : handleUpdateEdge())
            "
          />
        </q-btn-group>

        <q-space />

        <q-btn-group push class="full-width  q-ma-sm">       
          <q-btn
            v-if="getLastNode"
            no
            dense
            :disable="!getLastNode"
            class="full-width"
            push
            no-caps
            @click="handleRemoveNode"
            :label="'Supprimer: ' + getLastNode.name"
            icon="delete"
            color="red"
          />
          <q-separator vertical />
          <q-btn
            dense
            :disable="graph.selectedEdge == null"
            class="full-width"
            push
            @click="handleRemoveEdge"
            no-caps
            label="Supprimer ARC"
            icon="delete"
            color="red"
          />
        </q-btn-group>

        <q-btn
          :disable="graph.edges.length <= 0"
          @click="handleResoudre"
          no-caps
          color="positive"
          label="Résoudre"
          class="full-width"
        />
        <!-- btn etape -->
        <q-separator class=" full-width" spaced color="grey" />
        <label class=" full-width text-center" style="color: #344973;"> <strong>Etapes de résolution:</strong> </label>

        <q-btn-group push class="full-width  q-ma-sm" >
          <q-btn
            dense
            :disable="qTable.dataShow.length === 0 || qTable.data.length === 0"
            class="full-width"
            push
            @click="handlePrecedant"
            no-caps
            icon="undo"
            text-color="primary"
          />
          <q-separator vertical />
          <q-btn
            no
            dense
            :disable="
              qTable.data.length === qTable.dataShow.length ||
                qTable.data.length === 0
            "
            class="full-width"
            no-caps
            push
            @click="handleSuivant"
            icon="redo"
            text-color="primary"
          />
          <q-separator vertical />
          <q-btn
            dense
            :disable="
              qTable.data.length !== qTable.dataShow.length ||
                qTable.data.length === 0
            "
            class="full-width"
            push
            @click="handleDessiner"
            no-caps
            label="Chemin Minimale"
            text-color="positive"
          />
        </q-btn-group>
      </q-card-actions>
    </q-card>
  </div>
</template>

<script lang="ts">
import { defineComponent, ref } from '@vue/composition-api';
import { useGraph } from './useGraph';
import { param, arc } from './panel';
import { useDijkstra } from './useDijkstra';
import { qTable } from './table';
import { cloneDeep } from 'lodash';
import { Graph } from './useGraph.type';

export default defineComponent({
  name: 'Panel',
  setup(_, { root: { $q } }) {
    const saveLabel = ref('');
    const {
      graph,
      addNodes,
      addEdge,
      updateAdge,
      removeEdge,
      removeNode,
      getLastNode
    } = useGraph();
    const {
      setDijkstraNodes,
      dijkstra,
      responseColore,
      initEdgeColor
    } = useDijkstra();

    function handleAddNode() {
      addNodes();
      arc.value = 1;
    }

    function handleAddEdge() {
      addEdge(arc.value as number);
      arc.value = 1;
    }

    function handleUpdateEdge() {
      updateAdge(arc.value as number);
      arc.value = 1;
    }

    function handleRemoveEdge() {
      removeEdge();
      graph.selectedEdge = null;
      graph.selectedNodes = [];
    }

    function handleRemoveNode() {
      const isRemoved = removeNode();
      if (isRemoved) {
        graph.selectedEdge = null;
        graph.selectedNodes = [];
      } else {
        $q.notify({
          message: "Ce sommet est liée à d'autre(s) sommet.",
          type: 'warning',
          position: 'bottom'
        });
      }
    }

    function handleResoudre() {
      setDijkstraNodes(JSON.parse(JSON.stringify(graph)));
      dijkstra(0);
      initEdgeColor();
      qTable.dataShow = [];
    }

    function handleSuivant() {
      let data = cloneDeep(qTable.data[qTable.dataShow.length]);

      qTable.dataShow.push(data);
    }

    function handlePrecedant() {
      qTable.dataShow.pop();
      initEdgeColor();
    }

    function handleDessiner() {
      responseColore();
    }

    function btnSave(label: string) {
      localStorage.setItem(label, JSON.stringify(graph));
      saveLabel.value = label;
    }

    function btnLoad(label: string) {
      if (localStorage.getItem(label)) {
        Object.assign(graph, JSON.parse(localStorage.getItem(label) as string));
        saveLabel.value = label;
      }
    }

    return {
      arc,
      handleAddNode,
      handleAddEdge,
      handleUpdateEdge,
      param,
      graph,
      addNodes,
      addEdge,
      updateAdge,
      setDijkstraNodes,
      dijkstra,
      handleRemoveEdge,
      handleRemoveNode,
      getLastNode,
      qTable,
      responseColore,
      handleResoudre,
      handleSuivant,
      handlePrecedant,
      handleDessiner,
      btnSave,
      btnLoad,
      saveLabel
    };
  }
});
</script>

<style lang="css" src="vue-d3-network/dist/vue-d3-network.css"></style>
