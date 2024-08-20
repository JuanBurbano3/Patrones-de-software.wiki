/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 */

package com.mycompany.mavenproject1;

/**
 *
 * @author JUAN JOSE
 */
public class Mavenproject1 {

    public static void main(String[] args) {
       Logger logger_1 = Logger.getInstance();
       Logger logger_2 = Logger.getInstance();
       
       logger_1.setValue("Messagge");
        System.out.println(logger_2.getValue());
    } 
    
}
