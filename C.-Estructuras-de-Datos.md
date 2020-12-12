## Descripción
En relación con las estructuras de datos utilizadas se implementaron las siguientes:
***
### Binary Search Tree
Un árbol binario de búsqueda, es un árbol binario con la propiedad de que todos los elementos almacenados en el subárbol izquierdo de cualquier nodo x son menores que el elemento almacenado en x ,y todos los elementos almacenados en el subárbol derecho de x son mayores que el elemento almacenado en x.
El método que será mostrado a continuación es el encargado de la inserción de un nuevo nodo a árbol en cuestión:

` Public void insert(int data){

        NodeBST newNode = new NodeBST(data);
        if(root == null){
            root = newNode;
        }
        else{
            NodeBST aux = root;
            NodeBST dad;
            while(true){
                dad = aux;
                if(data < aux.data){
                    aux = aux.left;
                    if(aux == null){
                        dad.left = newNode;
                        return;
                    }
                }
                else{
                    aux = aux.right;
                    if(aux == null){
                        dad.right = newNode;
                        return;
                    }
                }
            }
        }
    }`  
### B Tree
La idea tras los árboles-B es que los nodos internos deben tener un número variable de nodos hijo dentro de un rango predefinido. Cuando se inserta o se elimina un dato de la estructura, la cantidad de nodos hijo varía dentro de un nodo. Para que siga manteniéndose el número de nodos dentro del rango predefinido, los nodos internos se juntan o se parten.
El método que será mostrado a continuación es el encargado de la inserción de un nuevo nodo a árbol en cuestión:

`public boolean add(T value) {

        if (root == null) {
            root = new Node<T>(null, maxKeySize, maxChildrenSize);
            root.addKey(value);
        } else {
            Node<T> node = root;
            while (node != null) {
                if (node.numberOfChildren() == 0) {
                    node.addKey(value);
                    if (node.numberOfKeys() <= maxKeySize) {

                        break;
                    }

                    split(node);
                    break;
                }

                T lesser = node.getKey(0);
                if (value.compareTo(lesser) <= 0) {
                    node = node.getChild(0);
                    continue;
                }

                int numberOfKeys = node.numberOfKeys();
                int last = numberOfKeys - 1;
                T greater = node.getKey(last);
                if (value.compareTo(greater) > 0) {
                    node = node.getChild(numberOfKeys);
                    continue;
                }

                for (int i = 1; i < node.numberOfKeys(); i++) {
                    T prev = node.getKey(i - 1);
                    T next = node.getKey(i);
                    if (value.compareTo(prev) > 0 && value.compareTo(next) <= 0) {
                        node = node.getChild(i);
                        break;
                    }
                }
            }
        }

        size++;

        return true;
    }`

### AVL Tree
### Splay Tree


