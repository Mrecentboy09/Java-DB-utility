/**
 * MongoConnector Utility
 * This class simulates a connection to a MongoDB database.
 */
public class MongoConnector {

    private String connectionString;

    // Constructor to initialize the database path
    public MongoConnector(String uri) {
        this.connectionString = uri;
    }

    /**
     * @return boolean Success status
     */
    public boolean connect() {
        System.out.println("Connecting to: " + this.connectionString);
        
        // Simulating logic: If URI is empty, connection fails
        if (this.connectionString == null || this.connectionString.isEmpty()) {
            System.err.println("ERROR: Connection String is missing!");
            return false;
        }

        System.out.println("✅ Connection established successfully.");
        return true;
    }

    public static void main(String[] args) {
        // Example usage for the documentation
        MongoConnector db = new MongoConnector("mongodb+srv://abhay:dublin2026@cluster0.mongodb.net/");
        db.connect();
    } 
}
