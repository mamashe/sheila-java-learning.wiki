Classes

1. public class JuiceSeller{
   }

2. public class JuiceBuyer{
   }

3. public class Orange{
   }

4. public class Pineapple{
   }

5. public class Lemon{
   }

Main method class

6. public class JuiceSimulationApp{
   }

API (Interface) for all classes

7. public interface Simulation{

//Calculate number of glasses of each type of juice

        public int juiceBottles();

//Buyers Preference

        public String orange();

        public String pineapple();

        public String lemon();

        public int buyers();

        public int sellingAmount();

   }
