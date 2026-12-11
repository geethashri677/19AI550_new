# Ex.No: 10 – Implementation of 2D Game (Catch the Falling Objects – Basket Game)
### DATE: 11-12-26                                                                         
### REGISTER NUMBER : 212225220032
### AIM: 
To create a simple 2D basket game using Unity where the player catches falling objects
### Algorithm:
```
1. Open Unity and create a 2D project.
2. Create a basket as the player.
3. Create falling objects.
4. Add Rigidbody2D and Collider2D.
5. Move the basket using arrow keys.
6. Make objects fall from the top.
7. Detect collision between basket and objects.
8. Increase the score when an object is caught.
9. Run and test the game.
```  
### Program:
```
using UnityEngine;

public class BasketController : MonoBehaviour
{
    public float speed = 5f;

    void Update()
    {
        float move = Input.GetAxis("Horizontal");
        transform.Translate(Vector2.right * move * speed * Time.deltaTime);
    }
}
```
### Output:
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/b220ea3c-4657-4ee8-979f-aebd53c12990" />
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/45bc3f2b-99e8-4643-909b-0c22350fb9f0" />
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/fd6aaa78-8429-407e-8582-f334302f87d3" />
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/21141d22-ca43-4437-ae51-27910b91a8b4" />
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/c6b4f2d7-f0e5-496e-9384-92413760a650" />
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/20d6f8ef-26a6-43ca-aaa2-009462d72a30" />







### Result:
Thus, the 2D Basket Game was successfully created and executed using Unity. The player can move the basket and catch the falling objects.
