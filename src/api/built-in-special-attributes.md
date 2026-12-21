# Attributi speciali integrati {#built-in-special-attributes}

## key {#key}

L'attributo speciale `key` è usato principalmente come suggerimento per l'algoritmo del DOM virtuale di Vue, per identificare i vnode quando confronta la nuova lista di nodi con la vecchia.

- **Valore atteso:** `number | string | symbol`

- **Dettagli**

  Senza key, Vue usa un algoritmo che minimizza lo spostamento degli elementi e cerca di aggiornare/riutilizzare gli elementi dello stesso tipo sul posto il più possibile. Con le key, riordinerà gli elementi in base al cambiamento di ordine delle key, e gli elementi con key non più presenti saranno sempre rimossi / distrutti.

  I figli dello stesso genitore comune devono avere **key univoche**. Key duplicate causeranno errori di rendering.

  Il caso d'uso più comune è in combinazione con `v-for`:

  ```vue-html
  <ul>
    <li v-for="item in items" :key="item.id">...</li>
  </ul>
  ```

  Può anche essere usato per forzare la sostituzione di un elemento/componente invece del suo riutilizzo. Può essere utile quando si vuole:

  - Attivare correttamente gli hook del ciclo di vita di un componente
  - Attivare le transizioni

  Per esempio:

  ```vue-html
  <transition>
    <span :key="text">{{ text }}</span>
  </transition>
  ```

  Quando `text` cambia, lo `<span>` sarà sempre sostituito invece di aggiornato, quindi verrà attivata una transizione.

- **Vedi anche** [Guida - Rendering di liste - Mantenere lo stato con `key`](/guide/essentials/list#maintaining-state-with-key)

## ref {#ref}

Indica un [template ref](/guide/essentials/template-refs).

- **Valore atteso:** `string | Function`

- **Dettagli**

  `ref` è usato per registrare un riferimento a un elemento o a un componente figlio.

  Nella Options API, il riferimento sarà registrato nell'oggetto `this.$refs` del componente:

  ```vue-html
  <!-- stored as this.$refs.p -->
  <p ref="p">hello</p>
  ```

  Nella Composition API, il riferimento sarà memorizzato in un ref con nome corrispondente:

  ```vue
  <script setup>
  import { useTemplateRef } from 'vue'

  const pRef = useTemplateRef('p')
  </script>

  <template>
    <p ref="p">hello</p>
  </template>
  ```

  Se usato su un semplice elemento DOM, il riferimento sarà quell'elemento; se usato su un componente figlio, il riferimento sarà l'istanza del componente figlio.

  In alternativa, `ref` può accettare un valore funzione, che offre pieno controllo su dove memorizzare il riferimento:

  ```vue-html
  <ChildComponent :ref="(el) => child = el" />
  ```

  Una nota importante sui tempi di registrazione dei ref: poiché i ref stessi sono creati come risultato della funzione di rendering, è necessario attendere che il componente sia montato prima di accedervi.

  Anche `this.$refs` non è reattivo, quindi non dovrebbe essere usato nei template per il data-binding.

- **Vedi anche**
  - [Guida - Template Refs](/guide/essentials/template-refs)
  - [Guida - Tipizzare i Template Refs](/guide/typescript/composition-api#typing-template-refs) <sup class="vt-badge ts" />
  - [Guida - Tipizzare i Template Refs dei componenti](/guide/typescript/composition-api#typing-component-template-refs) <sup class="vt-badge ts" />

## is {#is}

Usato per collegare [componenti dinamici](/guide/essentials/component-basics#dynamic-components).

- **Valore atteso:** `string | Component`

- **Uso su elementi nativi**
 
  - Supportato solo in 3.1+

  Quando l'attributo `is` è usato su un elemento HTML nativo, sarà interpretato come un [elemento integrato personalizzato](https://html.spec.whatwg.org/multipage/custom-elements.html#custom-elements-customized-builtin-example), che è una funzionalità nativa della piattaforma web.

  Esiste tuttavia un caso d'uso in cui può essere necessario che Vue sostituisca un elemento nativo con un componente Vue, come spiegato in [Avvertenze sul parsing dei template nel DOM](/guide/essentials/component-basics#in-dom-template-parsing-caveats). È possibile anteporre `vue:` al valore dell'attributo `is`, così che Vue renderizzi invece l'elemento come componente Vue:

  ```vue-html
  <table>
    <tr is="vue:my-row-component"></tr>
  </table>
  ```

- **Vedi anche**

  - [Elemento speciale integrato - `<component>`](/api/built-in-special-elements#component)
  - [Componenti dinamici](/guide/essentials/component-basics#dynamic-components)
