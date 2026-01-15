# PF--Assignment
Qno. 3


// Online Java Compiler
// Use this editor to write, compile and run your Java code online

 public class DiscountedPrice {
    public static void main(String[] args) {

        double originalPrice = 2000;
        double discountPercent = 10;

        double discount = (discountPercent / 100) * originalPrice;
        double discountedPrice = originalPrice - discount;

        System.out.println("Discounted Selling Price = " + discountedPrice);
    }
}
