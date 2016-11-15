This repository have small and effecient code samples. For this reason , this repository name is **Code Less Do More**

## ExceptionHandler

This class prevent repeated try/catch blocks (according to DRY prinsible).It is static class. It have three method which are 

  T ExecuteFunction<T>(Func<T> function)

  CustomResult<T> ExecuteFunction<T>(Func<T> function) 

  CustomResult<T> ExecuteFunction<T>(Func<T> function, ref string errorMessage)

  You should put the class in your core project(Recommended)

***Classical Exception Handling***

        public void Division()
        {
            try
            {
                int number1 = 5;
                int number2 = 0;

                int result = number1 / number2;

            }
            catch (Exception ex)
            {
                throw ex;
            }
        }

**_With ExceptionHandler_**

        public void DivisionByZero()
        {
            int number1 = 5;
            int number2 = 0;

            var result = ExceptionHandler.ExecuteFunction(() => number1 / number2);
        }



            
 