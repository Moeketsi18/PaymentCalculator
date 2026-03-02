package paymentcalculator;

import javax.swing.JOptionPane;

public class PaymentCalculator {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // TODO code application logic here
        Payroll payroll = new Payroll();

        double hours = 0.0;
        double wage = 0.0;
        
        String textHours = JOptionPane.showInputDialog(null, "Please enter your work hours");
        String textWage = JOptionPane.showInputDialog(null, "Please enter your wages");
        
        hours = Double.parseDouble(textHours);
        wage = Double.parseDouble(textWage);     
        
        double weeklyPay = payroll.calculateGross(hours, wage);
        JOptionPane.showMessageDialog(null,"You are earning R"+ weeklyPay +  " per week");
    }

    public static class Payroll {

        public double calculateGross(double hrsWorked, double hrlyWage) {
            double finalGross = hrsWorked * hrlyWage;
            return finalGross;
        }
    }
}
