# Installation
    ```
    npm install vue-idb --save
    ```

# Configuration

To be enable to use vue-idb you have to make a bit of configuration. Here is the options object
    ```json
    {
      database: 'bigtest',
      schemas: [
        { tests: 'id, title, created_at, updated_at' },
        { bigs: 'uuid, caption, creation, update' }
      ],
      options: {
        tests: { type: 'list', primary: 'id', label: 'title', updated_at: 'updated_at' },
        bigs: { type: 'biglist', primary: 'uuid', label: 'caption', updated_at: 'update' }
      },
      apis: {
        bigs: {
          all: () => axios.get('/dev/data/bigdata.json')
        }
      }
    }
    ```