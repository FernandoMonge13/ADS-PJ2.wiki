### Comunicación

Para llegar a cabo la comunicación entre sockets de C# y Java se utilizó una clase llamada Message que funciona como recipiente de los datos a enviar a través de los sockets, ya que los atributos de esta clase se modifican para almacenar los datos que se desean enviar. Existe una versión de dicha clase (Message) tanto en Java como C# y a continuación se muestra su versión en Java:

`
public class Message {

    public String tree_print;
    public int player;
    public int id;
    public int new_node;
    public int challenge; // id de challenge
    public int winCondition; // cantidad de nodos para ganar
    public boolean win; // si alguien gana
    public boolean checkeo;
    public boolean exit;
    public int winner; // quien gana`

Una vez se crea una instancia de esta clase y se le asignan los elementos que se desean enviar, se transforma a un string en formato json mediante la biblioteca Jackson en Java y en C# se utiliza una biblioteca propia de Unity. Una vez se tiene la clase en un string con formato json, se convierte este string en un arreglo de bytes, el cual finalmente es enviado a través de los sockets. Al recibir este mensaje con un arreglo de bytes, ya sea en C# o en Java se realiza el mismo proceso de transformar los mismo de nuevo a un String, que debido a su formato json se convierte en objeto gracias a la blibioteca respectiva de cada lenguaje. Al tener el mensaje recibido ya transformado en una instancia de Message, se extraen los datos recibidos mediante los atributos del objeto. A continuación se muestra el fragmento de código en Java donde se recibe y se envía un mensaje.
Recepción del mensaje en Java:

`
public static boolean Init () throws IOException {

        ServerSocket serverSocket = new ServerSocket(3925);
        System.out.println("receiving");
        Socket socket = serverSocket.accept();
        System.out.println("received");
        InputStream inputStream = socket.getInputStream();
        OutputStream outputStream = socket.getOutputStream();

        // Receiving (received bytes array to string)
        byte[] lenBytes = new byte[4];
        inputStream.read(lenBytes, 0, 4);
        int len = (((lenBytes[3] & 0xff) << 24) | ((lenBytes[2] & 0xff) << 16) |
                ((lenBytes[1] & 0xff) << 8) | (lenBytes[0] & 0xff));
        byte[] receivedBytes = new byte[len];
        inputStream.read(receivedBytes, 0, len);
        String received_string = new String(receivedBytes, 0, len);
        System.out.println("Server received: " + received_string);

        // String received message to Object
        Message message = Jason.stringToObject(received_string);
        System.out.println("Tree: ");
        System.out.println(message.getTree_print());

        if (!message.checkeo) {
            message.tree_print = Tracker.obtenerInstancia().addNode(message.player, message.new_node, message.id); //Se actualiza el arbol del jugador
            message.win = Tracker.obtenerInstancia().checkWin(message.player, message.id); // Verifica si se ha ganado un challenge
`

Envío del mensaje en Java:

`
public static boolean Init () throws IOException {

        //Object to String
        String object_in_string = Jason.objectToString(message);
        // Sending
        String toSend = object_in_string;
        byte[] toSendBytes = toSend.getBytes();
        int toSendLen = toSendBytes.length;
        byte[] toSendLenBytes = new byte[4];
        toSendLenBytes[0] = (byte)(toSendLen & 0xff);
        toSendLenBytes[1] = (byte)((toSendLen >> 8) & 0xff);
        toSendLenBytes[2] = (byte)((toSendLen >> 16) & 0xff);
        toSendLenBytes[3] = (byte)((toSendLen >> 24) & 0xff);
        outputStream.write(toSendLenBytes);
        outputStream.write(toSendBytes);

        socket.close();
        serverSocket.close();`


De forma concreta, el protocolo de comunicación implementado consiste en que java se encuentra siempre esperando recibir un mensaje, y al recibir el mismo desde C#, actualiza datos del juego que maneja Java con los datos recibidos sobre las acciones del jugador y Java envía un mensaje de respuesta con los datos más actualizados de diferentes aspectos del juego, como por ejemplo la representación visual de los árboles del jugador. 