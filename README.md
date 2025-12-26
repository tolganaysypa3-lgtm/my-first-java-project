public class Main {
    public static void main(String[] args) {

        Product apple = new Product(1, "Apple", 0.5, 100);
        Customer customer = new Customer(1, "Ali", 20.0, 0);
        Store store = new Store("Green Grocery", "Almaty", 100, 0);

        System.out.println(apple);
        System.out.println(customer);
        System.out.println(store);

        store.sellProduct(apple, customer, 10);

        System.out.println("\nAfter purchase:");
        System.out.println(apple);
        System.out.println(customer);
        store.showRevenue();
    }
}


