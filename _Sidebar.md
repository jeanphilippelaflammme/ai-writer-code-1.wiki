# Voici un exemple de code Python qui calcule la somme des nombres pairs dans une liste:

``def sum_of_even_numbers(numbers):``
    ``total = 0``
    ``for number in numbers:``
        ``if number % 2 == 0:``
            ``total += number``
    ``return total``

``numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]``
``result = sum_of_even_numbers(numbers)``
``print("La somme des nombres pairs dans la liste est:", result)``

## Ce script définit une fonction sum_of_even_numbers qui prend une liste de nombres en entrée et renvoie la somme des nombres pairs dans la liste. 

### Le script crée ensuite une liste de nombres de 1 à 10, appelle la fonction sum_of_even_numbers avec cette liste et affiche le résultat à l’écran.


