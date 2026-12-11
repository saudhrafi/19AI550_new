# Ex.No: 10 Implementation of 2D/3D game - Flappy Bird

### REGISTER NUMBER : 212225240085

### AIM:
To develop a 2D arcade game (Flappy Bird) in Unity using C# scripts for player physics, procedural obstacle spawning, collision detection, and UI score management.

### Algorithm:
1. Start Unity and create a new 2D Core project, importing the bird and pipe sprites into the Assets folder.
2. Create the Bird GameObject with a Sprite Renderer, Rigidbody2D (for gravity), and CircleCollider2D, and attach the BirdScript to apply upward velocity when the Space key is pressed.
3. Build a Pipe Prefab consisting of top and bottom pipe obstacles with BoxCollider2D components and a central trigger zone (PipeMiddle) with PipeMiddleScript to detect successful passes.
4. Attach PipeMoveScript to the pipe prefab to move pipes continuously from right to left and destroy them once they cross the off-screen dead zone.
5. Create a Pipe Spawner GameObject with PipeSpawnScript to instantiate new pipe prefabs at fixed time intervals with randomized vertical height offsets.
6. Set up the UI Canvas with a Score Text element and a Game Over panel, linking them to a Logic Manager GameObject tagged "Logic" containing LogicScript.
7. Trigger gameOver() upon bird collision with any pipe and provide a restart button linked to restartGame() to reload the active scene.


Program:
1. BirdScript.cs
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BirdScript : MonoBehaviour
{
    public Rigidbody2D myRigidbody;
    public float flapStrength;
    public LogicScript logic;
    public bool birdIsAlive = true;

    // Start is called before the first frame update
    void Start()
    {
        logic = GameObject.FindGameObjectWithTag("Logic").GetComponent<LogicScript>();
    }

    // Update is called once per frame
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Space) && birdIsAlive)
        {
            myRigidbody.velocity = Vector2.up * flapStrength;
        }
    }

    private void OnCollisionEnter2D(Collision2D collision)
    {
        logic.gameOver();
        birdIsAlive = false;
    }
}
```
PipeMoveScript.cs
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PipeMoveScript : MonoBehaviour
{
    public float moveSpeed = 5;
    public float deadZone = -45;

    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        if (transform.position.x > deadZone)
        {
            Destroy(gameObject);
        }
    }
}
```
PipeSpawnScript.cs
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PipeSpawnScript : MonoBehaviour
{
    public GameObject pipe;
    public float spawnRate = 2;
    private float timer = 0;
    public float heightOffset = 10;

    // Start is called before the first frame update
    void Start()
    {
        spawnPipe();
    }

    // Update is called once per frame
    void Update()
    {
        if (timer < spawnRate)
        {
            timer = timer + Time.deltaTime;
        }
        else
        {
            spawnPipe();
            timer = 0;
        }
    }

    void spawnPipe()
    {
        float lowestPoint = transform.position.y - heightOffset;
        float highestPoint = transform.position.y + heightOffset;

        Instantiate(pipe, new Vector3(transform.position.x, Random.Range(lowestPoint, highestPoint), 0), transform.rotation);
    }
}
```

PipeMiddleScript.cs
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PipeMiddleScript : MonoBehaviour
{
    public LogicScript logic;

    // Start is called before the first frame update
    void Start()
    {
        logic = GameObject.FindGameObjectWithTag("Logic").GetComponent<LogicScript>();
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.gameObject.layer == 3)
        {
            logic.addScore(1);
        }
    }
}
```

LogicScript.cs
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.SceneManagement;

public class LogicScript : MonoBehaviour
{
    public int playerScore;
    public Text scoreText;
    public GameObject gameOverScreen;

    [ContextMenu("Increase Score")]
    public void addScore(int scoreToAdd)
    {
        playerScore = playerScore + scoreToAdd;
        scoreText.text = playerScore.ToString();
    }

    public void restartGame()
    {
        SceneManager.LoadScene(SceneManager.GetActiveScene().name);
    }

    public void gameOver()
    {
        gameOverScreen.SetActive(true);
    }
}
```

Output:
<img width="1917" height="1198" alt="Screenshot 2026-12-11 183336" src="https://github.com/user-attachments/assets/7a239ffb-074c-47ca-9a2e-ac522a534bd9" />


Result:
Thus the game was developed using Unity and adopted procedural obstacle generation and physics-based game AI technology.
