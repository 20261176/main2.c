#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <stdbool.h>

//맵의 생성
int map[4][4] = {0};
bool addNumberBlock = false;
int spawnTimer = 0;

typedef struct {
    char name[30];
    int round;
} Ranking;

//맵 출력
void printCurrentMap() {
    for (int i=0; i<4; i++) {
        for (int j=0; j<4; j++) {
            if (map[i][j] == -1) printf("  X ");
            else printf("%3d ", map[i][j]);
        }
        printf("\n");
    }
}

//게임 종료 판정
bool isGameEnd() {
    //0이 있다면 false
    for (int i=0; i<4; i++) {
        for (int j=0; j<4; j++) {
            if (map[i][j] == 0) return false;
        }
    }

    // 가로 확인
    for (int i=0; i<4; i++) {
        for (int j=0; j<3; j++) {
            if (map[i][j] != -1 && map[i][j+1] != -1 && map[i][j] == map[i][j+1]) return false;
        }
    }

    // 세로 확인
    for (int i=0; i<3; i++) {
        for (int j=0; j<4; j++) {
            if (map[i][j] != -1 && map[i+1][j] != -1 && map[i][j] == map[i+1][j]) return false;
        }
    }

    return true;
}

// 게임 데이터 세이브 함수
void saveGameData(char name[], int round) {
    FILE *fp = fopen("rank.txt", "a");

    if (fp == NULL) {
        printf("File save failed\n");
        return;
    }

    fprintf(fp, "%s %d\n", name, round);

    fclose(fp);
}

void processLineLeft(int line[4]) {

    int result[4] = {0};

    int pos = 0;

    while (pos < 4) {

        if (line[pos] == -1) {
            result[pos] = -1;
            pos++;
            continue;
        }

        int end = pos;

        while (end < 4 && line[end] != -1)
            end++;

        int nums[4];
        int cnt = 0;

        for (int i=pos; i<end; i++) {
            if (line[i] > 0)
                nums[cnt++] = line[i];
        }

        int write = pos;

        for (int i=0; i<cnt; i++) {

            if (i < cnt-1 && nums[i] == nums[i+1]) {

                addNumberBlock = true;

                if (nums[i] == 1)
                    result[write++] = -1;
                else
                    result[write++] = nums[i] / 2;

                i++;
            }
            else {
                result[write++] = nums[i];
            }
        }

        pos = end;
    }

    memcpy(line, result, sizeof(int) * 4);
}

void processLineRight(int line[4]) {

    int rev[4];

    for (int i=0; i<4; i++)
        rev[i] = line[3-i];

    processLineLeft(rev);

    for (int i=0; i<4; i++)
        line[i] = rev[3-i];
}

// 게임 내 보드 이동 함수 (w, a, s, d)
void moveLeft() {

    for (int row=0; row<4; row++) {
        processLineLeft(map[row]);
    }
}

void moveRight() {

    for (int row=0; row<4; row++) {
        processLineRight(map[row]);
    }
}

void moveUp() {

    for (int col=0; col<4; col++) {

        int line[4];

        for (int row=0; row<4; row++) {
            line[row] = map[row][col];
        }

        processLineLeft(line);

        for (int row=0; row<4; row++) {
            map[row][col] = line[row];
        }
    }
}

void moveDown() {

    for (int col=0; col<4; col++) {

        int line[4];

        for (int row=0; row<4; row++) {
            line[row] = map[row][col];
        }

        processLineRight(line);

        for (int row=0; row<4; row++) {
            map[row][col] = line[row];
        }
    }
}

// 이동 방향 입력 함수
// 이동한 칸이 없을 시 false를 반환, 반대는 true를 반환
bool moveDirection(char dir) {
    // 확인하기 위한 맵1 만들기
    int map1[4][4];
    memcpy(map1, map, sizeof(map));

    switch (dir) {
        case 'w' :
            moveUp();
            break;

        case 'a' :
            moveLeft();
            break;

        case 's' :
            moveDown();
            break;

        case 'd' :
            moveRight();
            break;

        default :
            printf("Invalid input. Please enter w, a, s, or d.\n");
            return false;
    }

    if (memcmp(map1, map, sizeof(map)) == 0) return false;
    return true;
}

// 맵 안에 숫자 생성 함수
void spawnBlock() {
    int emptyCount = 0;

    for (int i=0; i<4; i++) {
        for (int j=0; j<4; j++) {
            if (map[i][j] == 0) {
                emptyCount++;
            }
        }
    }

    if (emptyCount == 0) return;

    int target = rand() % emptyCount;
    int cnt = 0;

    // 맵 내에 랜덤으로 한 칸 생성
    for (int i=0; i<4; i++) {
        for (int j=0; j<4; j++) {
            if (map[i][j] == 0) {
                if (cnt == target) {
                    // 랜덤 확률로 숫자 생성 (1 = 20%, 2 = 35%, 4 = 25%, 8 = 12%, 16 = 5%, 32 = 2%, 64 = 1%)
                    int t = rand()%1000;
                    if (t < 200) map[i][j] = 1;
                    else if (t < 550) map[i][j] = 2;
                    else if (t < 800) map[i][j] = 4;
                    else if (t < 920) map[i][j] = 8;
                    else if (t < 970) map[i][j] = 16;
                    else if (t < 990) map[i][j] = 32;
                    else map[i][j] = 64;
                }
                cnt++;
            }
        }
    }
}

// 시드에 따른 맵 생성 함수
void createMap(unsigned int seed) {
    srand(seed);

    memset(map, 0, sizeof(map));

    int x1 = rand()%4, y1 = rand()%4;
    int x2 = rand()%4, y2 = rand()%4;

    while(x1 == x2 && y1 == y2) {
        x2 = rand()%4, y2 = rand()%4;
    }

    map[x1][y1] = 8;
    map[x2][y2] = 8;
}

// 일반 게임 함수
void mainGamemode() {
    int curRound = 1;
    unsigned int seed = time(NULL);

    createMap(seed);
    spawnTimer = rand()%3 + 1;

    while(1) {
        addNumberBlock = false;

        printf("Seed: %u\n--------[Round: %d]\n", seed, curRound);
        printCurrentMap();

        if (isGameEnd()) {
            printf("Game Over! Your score: %d\n", curRound);
            char name[30];

            printf("Enter name: ");
            scanf("%29s", name);
            printf("\n");

            saveGameData(name, curRound);
            break;
        }

        char dir;

        printf("Input(wasd): ");
        scanf(" %c", &dir);

        if(moveDirection(dir)) {
            if (addNumberBlock) spawnBlock();

            spawnTimer--;

            if (spawnTimer <= 0) {
                spawnBlock();
                spawnTimer = rand()%3 + 1;
            }

            curRound++;
        }
    }
}

// 시드 게임 함수
void seedsetGamemode() {
    unsigned int seed;
    int curRound = 1;

    printf("*Seed game does not support ranking.\nEnter seed: ");
    scanf("%u", &seed);

    createMap(seed);
    spawnTimer = rand()%3 + 1;

    while(1) {
        addNumberBlock = false;

        printf("\nSeed: %u\n--------[Round: %d]\n", seed, curRound);
        printCurrentMap();

        if (isGameEnd()) {
            printf("Game Over! Your score: %d\n", curRound);
            break;
        }

        char dir;

        printf("Input(wasd): ");
        scanf(" %c", &dir);

        if(moveDirection(dir)) {
            if (addNumberBlock) spawnBlock();

            spawnTimer--;

            if (spawnTimer <= 0) {
                spawnBlock();
                spawnTimer = rand()%3 + 1;
            }

            curRound++;
        }
    }
}

// 랭킹창 열기 함수
void openRanking() {
    FILE *fp = fopen("rank.txt", "r");

    if (fp == NULL) {
        printf("No ranking saved.\n");
        return;
    }

    Ranking rank[100];
    int count = 0;

    while (fscanf(fp, "%29s %d", rank[count].name, &rank[count].round) == 2) count++;

    fclose(fp);

    // 정렬
    for (int i=0; i<count-1; i++) {
        for (int j=0; j<count-1; j++) {
            if (rank[j].round < rank[j+1].round) {
                Ranking tmp = rank[j];
                rank[j] = rank[j+1];
                rank[j+1] = tmp;
            }
        }
    }

    printf("\n-------[Ranking]-------\n");

    int rankingIdx = 1;

    for (int i=0; i<count; i++) {
        if (i > 0 && rank[i].round != rank[i-1].round) rankingIdx = i+1;

        printf("%2d: %-15s - %d turns\n", rankingIdx, rank[i].name, rank[i].round);
    }

    printf("\n-----------------------\n");
}

// 메인 함수
int main(void) {
    while(1) {
        printf("---(64)---\nPlay normal game: p\nPlay seed game: s\nOpen ranking: r\nInput: r\nExit: q\nInput: ");
        char gameMode;
        scanf(" %c", &gameMode);

        switch (gameMode) {
            case 'p' :
                mainGamemode();
                break;

            case 's' :
                seedsetGamemode();
                break;

            case 'r' :
                openRanking();
                break;

            case 'q' :
                printf("Quit Game\n");
                return 0;

            default :
                printf("\nError. Please enter p, s, or r.\n");
                break;
        }
    }
}
