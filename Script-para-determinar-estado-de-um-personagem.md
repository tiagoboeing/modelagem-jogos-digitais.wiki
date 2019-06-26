Enquanto o estado atual do personagem for igual ao novo (gerado pela função `Random`), continuamos gerando novos. Esta abordagem possibilita maior imprevisibilidade.

```
void Update()
{
        time += Time.deltaTime;

        if (personas != null && personas.Length > 0)
        {
            int interval = r.Next(4, 20);
            int randomPerson = Random.person(personas.Length);
            bool state = Random.state();

            if (time >= lastState + 3.0f)
            {
                while (getState(personas[randomPerson]) == state)
                {
                    state = Random.state();
                }
                setState(personas[randomPerson].gameObject, state);

                lastState = time;
            }
        }
}
```

### Por que optar por `while`?

Para manter os estados e intervalos em que os mesmos são gerados, o while faz um bom papel, já que fica esperando o estado gerado anteriormente ser diferente do que acabou de ser obtido, dessa forma não há como garantir que o próximo estado será diferente e é justamente isso que queremos. Só será possível sair do laço quando o personagem for mutado, isto pode levar 1, 2, 5, 10 ciclos...

Uma abordagem que poderia ser utilizado caso mutar o objeto imediatamente fosse o comportamento desejado era de basicamente utilizar um `if`...

```
       if(getState(personas[randomPerson]) == state)
       {
            state = !state;
       }
       setState...
```
