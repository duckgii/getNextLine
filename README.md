<div align="center">

# get_next_line

**파일 디스크립터에서 한 줄씩 읽어 돌려주는 함수, 여러 fd를 동시에 읽는 보너스까지 구현**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![42Seoul](https://img.shields.io/badge/42Seoul-Circle_1-000000?style=flat-square)
![score](https://img.shields.io/badge/score-125%25_(bonus)-2EA043?style=flat-square)
![syscall](https://img.shields.io/badge/read_·_malloc_·_free-555555?style=flat-square)

</div>

> 42서울 1서클 과제입니다. 이 저장소에는 아직 소스 파일이 올라와 있지 않습니다. 같은 구현을 [push_swap 저장소의 `get_next_line/`](https://github.com/duckgii/pushswap/tree/main/get_next_line)에 넣어, checker가 표준 입력으로 명령어를 읽는 데 썼습니다. 아래 설명은 그 코드를 기준으로 합니다.

## 과제 소개

```c
char *get_next_line(int fd);
```

호출할 때마다 `fd`에서 개행(`\n`)까지 한 줄을 읽어 새로 할당한 문자열로 돌려주고, 더 읽을 내용이 없거나 에러가 나면 `NULL`을 돌려줍니다. 쓸 수 있는 함수는 `read`, `malloc`, `free`뿐이고, 한 번에 읽는 크기는 컴파일할 때 `-D BUFFER_SIZE=n`으로 정합니다.

## 구현

fd마다 노드 하나를 두고, 노드들을 연결 리스트로 이어 `static` 포인터 하나(`head`)로 관리합니다.

```c
typedef struct ss_list
{
    char            *content;   // 아직 돌려주지 않은 데이터
    int             fd_num;     // 이 노드가 맡은 fd
    struct ss_list  *next;
    int             buf_size;   // content에 할당한 크기
    int             str_len;    // content에 실제로 들어 있는 길이
}   t_tlist;
```

1. `find_fd`로 해당 fd의 노드를 찾고, 없으면 `new_node`로 리스트 끝에 붙입니다.
2. 남아 있는 데이터에 개행이 없으면 `get_read`가 개행이 나오거나 파일이 끝날 때까지 `BUFFER_SIZE`씩 읽어 붙입니다.
3. 개행까지 잘라 반환하고(`substr`), 개행 뒤에 남은 데이터는 노드의 `content` 앞쪽으로 당겨 다음 호출에 씁니다.
4. 파일 끝에 도달했거나 에러가 나면 그 fd의 노드만 `delete_node`로 지웁니다. 노드 생성이 실패하거나 `BUFFER_SIZE`가 0 이하이면 `all_free`로 리스트 전체를 해제합니다.

## 고민한 점

**fd별 버퍼를 무엇에 담을까.** 동시에 열 수 있는 fd 수의 최댓값인 `OPEN_MAX`는 OS마다 다릅니다. 그 크기로 고정 배열을 만드는 대신, 실제로 읽고 있는 fd만 연결 리스트 노드로 만들었습니다.

**버퍼를 얼마나 늘릴까.** 한 줄이 끝나지 않아 데이터가 계속 쌓이면, 읽을 때마다 딱 필요한 만큼 다시 할당하는 대신 버퍼 크기를 2배씩 늘렸습니다(`manage_buf`). 재할당과 복사 횟수를 줄이는 대신 메모리를 조금 더 쓰는 쪽으로 타협했습니다.

## 테스트한 경우

- `BUFFER_SIZE`가 1일 때와 아주 클 때
- 파일 대신 표준 입력(fd 0)에서 읽을 때
- 잘못된 fd를 넘겼을 때
- 마지막 줄이 개행 없이 끝나는 파일

동료 평가에서는 이런 코멘트를 받았습니다.

> "OPEN_MAX 안쓰시고 버퍼 처리도 잘하셔서 큰 파일들에도 문제가 전혀 없었습니다."

## 실행 가이드

이 저장소에는 아직 소스가 없어서, 아래 가이드는 [push_swap 저장소의 `get_next_line/`](https://github.com/duckgii/pushswap/tree/main/get_next_line) 코드를 받아 테스트용 `main.c`와 함께 컴파일합니다. 화면은 모두 macOS(Apple clang 21)에서 실제로 실행한 결과입니다.

### 준비물

| 운영체제 | 설치 명령 |
|:--|:--|
| macOS | `xcode-select --install` |
| Ubuntu | `sudo apt install build-essential git` |

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/pushswap.git gnl-src
ls gnl-src/get_next_line
```

`get_next_line.c`, `get_next_line_utils.c`, `get_next_line.h` 세 파일이 있으면 됩니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/getNextLine/01-files.png" width="720" alt="코드 받기">

작업할 폴더를 따로 만들어 세 파일을 복사합니다.

```bash
mkdir gnl && cp gnl-src/get_next_line/* gnl/ && cd gnl
```

### 2단계. 테스트 파일과 main.c 만들기

빈 줄과 개행 없이 끝나는 마지막 줄이 들어간 예제 파일을 만듭니다. `cat -e`는 줄 끝을 `$`로 보여 줘서 마지막 줄에 개행이 없는 것을 확인할 수 있습니다.

```bash
printf 'first line\nsecond line\n\nfourth line after empty line\nlast line without newline' > sample.txt
printf 'A-1\nA-2\nA-3\n' > a.txt
printf 'B-1\nB-2\n' > b.txt
cat -e sample.txt
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/getNextLine/02-sample.png" width="720" alt="예제 파일">

`main.c`는 파일 이름을 주지 않으면 표준 입력(fd 0)을, 여러 개 주면 파일들을 한 줄씩 번갈아 읽습니다. 함수가 `NULL`을 돌려주면 `NULL (끝)`을 찍습니다.

<details>
<summary><b>main.c 펼치기</b></summary>

```c
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include "get_next_line.h"

/* 파일을 주지 않으면 표준 입력을, 여러 개 주면 한 줄씩 번갈아 읽는다 */
int	main(int ac, char **av)
{
	int		fd[16];
	int		done[16];
	int		count;
	int		left;
	int		i;
	char	*line;

	count = ac - 1;
	if (count == 0)
		fd[0] = 0;
	i = 0;
	while (i < count && i < 16)
	{
		fd[i] = open(av[i + 1], O_RDONLY);
		i++;
	}
	if (count == 0)
		count = 1;
	i = 0;
	while (i < count)
		done[i++] = 0;
	left = count;
	while (left > 0)
	{
		i = 0;
		while (i < count)
		{
			if (!done[i])
			{
				line = get_next_line(fd[i]);
				if (line == NULL)
				{
					printf("[fd %d] NULL (끝)\n", fd[i]);
					done[i] = 1;
					left--;
				}
				else
				{
					printf("[fd %d] %s", fd[i], line);
					if (line[0] == '\0' || line[strlen(line) - 1] != '\n')
						printf("  (개행 없이 끝난 줄)\n");
					free(line);
				}
			}
			i++;
		}
	}
	return (0);
}
```

</details>

### 3단계. BUFFER_SIZE=1로 컴파일하고 실행

`-D BUFFER_SIZE=1`은 `read`를 1바이트씩 하라는 뜻입니다. 가장 느리지만 경계 처리를 확인하기 좋습니다.

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=1 main.c get_next_line.c get_next_line_utils.c -o gnl
./gnl sample.txt
```

빈 줄도 한 줄로 돌려주고, 마지막 줄은 개행 없이 돌려준 뒤 다음 호출에서 `NULL`이 나옵니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/getNextLine/03-bs1.png" width="720" alt="BUFFER_SIZE=1 실행">

### 4단계. BUFFER_SIZE를 바꿔 보기

```bash
for bs in 42 9999; do
  cc -Wall -Wextra -Werror -D BUFFER_SIZE=$bs main.c get_next_line.c get_next_line_utils.c -o gnl
  echo "== BUFFER_SIZE=$bs"; ./gnl sample.txt
done
```

버퍼 크기가 파일보다 커도 결과는 같습니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/getNextLine/04-bs-various.png" width="720" alt="BUFFER_SIZE 42, 9999">

### 5단계. 표준 입력에서 읽기

```bash
printf 'typed 1\ntyped 2\n' | ./gnl
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/getNextLine/05-stdin.png" width="720" alt="표준 입력">

### 6단계. 여러 fd를 번갈아 읽기 (보너스)

```bash
./gnl a.txt b.txt
```

fd 3과 fd 4를 한 줄씩 번갈아 읽어도 각 파일의 위치가 섞이지 않습니다. 짧은 `b.txt`가 먼저 끝나 `NULL`이 나오고, `a.txt`는 이어서 끝까지 읽힙니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/getNextLine/06-multi-fd.png" width="720" alt="여러 fd 번갈아 읽기">

### 7단계. 잘못된 fd

```bash
./gnl no_such_file.txt
```

`open`이 실패해 fd가 -1이 되고, `get_next_line(-1)`은 바로 `NULL`을 돌려줍니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/getNextLine/07-bad-fd.png" width="720" alt="잘못된 fd">

## 파일 구조 (push_swap/get_next_line)

```
get_next_line/
├── get_next_line.h        t_tlist 정의, BUFFER_SIZE 기본값 1
├── get_next_line.c        get_next_line, get_read, substr, find_fd, manage_buf
└── get_next_line_utils.c  str_join, find_n, new_node, delete_node, all_free
```
