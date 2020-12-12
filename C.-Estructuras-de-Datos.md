## Descripción
En relación con las estructuras de datos utilizadas se implementaron las siguientes:
***
### Binary Search Tree
Un árbol binario de búsqueda, es un árbol binario con la propiedad de que todos los elementos almacenados en el subárbol izquierdo de cualquier nodo x son menores que el elemento almacenado en x ,y todos los elementos almacenados en el subárbol derecho de x son mayores que el elemento almacenado en x.
El método que será mostrado a continuación es el encargado de la inserción de un nuevo nodo a árbol en cuestión:

` public void insert(int data){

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

***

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

***

### AVL Tree
Un árbol AVL es un árbol binario de búsqueda al cual se le añade la condición de equilibrio. Esta condición se refiere a cada nodo, donde la altura de los subárboles, tanto izquierdo como derecho pueden diferir a lo sumo en una unidad en relación con su altura.
El método que será mostrado a continuación es el encargado de la inserción de un nuevo nodo a árbol en cuestión:

`public void insert(int data){

        NodeAVL newNode = new NodeAVL(data);
        if (root == null){
            root = newNode;
        }
        else{
            root = insertAVl(newNode, root);
        }
    }
public NodeAVL insertAVl(NodeAVL newNode, NodeAVL subtree){

        NodeAVL newDad = subtree;

        if (newNode.data < subtree.data){
            if (subtree.left == null){
                subtree.left = newNode;
            }
            else{
                subtree.left = insertAVl(newNode, subtree.left);
                if ((getFe(subtree.left) - getFe(subtree.right)) == 2){
                    if (newNode.data < subtree.left.data){
                        newDad = leftRotation(subtree);
                    }
                    else{
                        newDad = leftDoubleRotation(subtree);
                    }
                }
            }
        }
        else if(newNode.data > subtree.data){
            if (subtree.right == null){
                subtree.right = newNode;

            }
            else{
                subtree.right = insertAVl(newNode, subtree.right);
                if ((getFe(subtree.right) - getFe(subtree.left)) == 2){
                    if (newNode.data > subtree.right.data){
                        newDad = rightRotation(subtree);
                    }
                    else{
                        newDad = rightDoubleRotation(subtree);
                    }
                }
            }

        }
        else{
            System.out.println("Duplicated");
        }

        if ((subtree.left == null) && (subtree.right != null)){
            subtree.fe = subtree.right.fe +1;
        }
        else if ((subtree.right == null) && (subtree.left != null)){
            subtree.fe = subtree.left.fe+1;
        }
        else {
            subtree.fe = Math.max(getFe(subtree.left), getFe(subtree.right)) +1;
        }
        return newDad;
    }`

***

### Splay Tree
Un árbol Splay es un Árbol binario de búsqueda auto-balanceable, con la propiedad adicional de que a los elementos accedidos recientemente se accederá más rápidamente en accesos posteriores. Realiza operaciones básicas como pueden ser la inserción, la búsqueda y el borrado en un tiempo del orden de O(log n).
El método que será mostrado a continuación es el encargado de la inserción de un nuevo nodo a árbol en cuestión:

`public void insert(int data){

        NodeSplay aux = root;
        NodeSplay p = null;
        while (aux != null){
            p = aux;
            if (data > p.data){
                aux = aux.right;
            }
            else{
                aux = aux.left;
            }
        }

        aux = new NodeSplay();
        aux.data = data;
        aux.parent = p;

        if (p == null){
            root = aux;
        }
        else if (data > p.data){
            p.right = aux;
        }
        else{
            p.left = aux;

        }
        Splay(aux);
        count ++;
    }`









