# Dheeksha-data-structure-17
#include <stdio.h>

int graph[4][4] = {
    {0,1,1,0},
    {1,0,0,1},
    {1,0,0,1},
    {0,1,1,0}
};

int visited[4]={0};

void bfs(int start){
    int queue[10], front=0, rear=0;

    queue[rear++]=start;
    visited[start]=1;

    while(front<rear){
        int v=queue[front++];
        printf("%d ",v);

        for(int i=0;i<4;i++){
            if(graph[v][i]==1 && !visited[i]){
                queue[rear++]=i;
                visited[i]=1;
            }
        }
    }
}

int main(){
    printf("BFS Traversal:\n");
    bfs(0);
    return 0;
}
BFS Traversal:
0 1 2 3
