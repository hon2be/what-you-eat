# MCP 서버 개발 가이드

## 📁 개발 디렉토리

### 실제로 개발하는 곳
- **`examples/server/src/`** ← 여기서 작업하세요!
  - 예: `examples/server/src/myServer.ts` 파일을 만들어서 서버 개발

### 건드리지 않는 곳
- **`packages/`** ← SDK 라이브러리 코드 (수정하지 않음)
  - `packages/server/` - MCP 서버 SDK
  - `packages/client/` - MCP 클라이언트 SDK
  - `packages/core/` - 공통 타입/유틸리티
  - 이 폴더들은 **읽기만** 하고, 직접 수정하지 않습니다.

## 🛠️ 기본 구조

### 1. 프로젝트 구조

```
what-you-eat-ncp/
├── packages/              # SDK 라이브러리 (수정하지 않음)
│   ├── server/           # 서버 SDK
│   ├── client/           # 클라이언트 SDK
│   └── core/             # 공통 코드
│
├── examples/             # 예제 코드 (여기서 개발!)
│   └── server/
│       └── src/
│           ├── simpleStreamableHttp.ts  ← 참고할 예제
│           └── myServer.ts             ← 여기에 새 서버 만들기
│
└── DEVELOPMENT_GUIDE.md  ← 이 파일
```

### 2. 툴 등록 위치

툴은 **`McpServer`** 인스턴스에서 등록합니다. Transport는 메시지 전달만 담당합니다.

```typescript
// examples/server/src/myServer.ts

import { McpServer, StreamableHTTPServerTransport } from '@modelcontextprotocol/server';
//                                      ↑ packages에서 import (사용만 함)

// 1. McpServer 인스턴스 생성
const server = new McpServer({ 
    name: 'my-server', 
    version: '1.0.0' 
});

// 2. 툴 등록 (여기가 핵심!)
server.registerTool('my-tool', {
    description: 'My custom tool',
    inputSchema: {
        // 입력 파라미터 정의
    }
}, async (args) => {
    // 3. 툴 구현 코드 작성
    return { content: [{ type: 'text', text: 'Result' }] };
});
```

## 📥 입력값 처리 및 반환 흐름

### 전체 흐름도

```
[AI 클라이언트]
  ↓ POST /mcp
  { "method": "tools/call", "params": { "name": "multi-greet", "arguments": { "name": "John" } } }

[Transport] handleRequest() → onmessage 호출

[McpServer] setRequestHandler (mcp.ts:179)
  ↓ request.params.arguments = { name: "John" } 받음

[McpServer] executeToolHandler (mcp.ts:326)
  ↓ args = { name: "John" } 전달

[당신의 툴 핸들러] (simpleStreamableHttp.ts:90)
  ↓ async ({ name }, extra) => {
  ↓   // name = "John" 사용
  ↓   return { content: [{ type: 'text', text: 'Good morning, John!' }] }
  ↓ }

[McpServer] return result (mcp.ts:225)
  ↓ CallToolResult 반환

[Server] transport.send() 호출
  ↓ JSON-RPC 응답 생성: { "jsonrpc": "2.0", "result": {...}, "id": "..." }

[Transport] send() → SSE 스트림 또는 JSON 응답으로 전송

[AI 클라이언트] 
  ↓ 응답 수신
  { "result": { "content": [{ "type": "text", "text": "Good morning, John!" }] } }
```

### 1. 입력값을 받는 곳

```typescript
// packages/server/src/server/mcp.ts:179
this.server.setRequestHandler(CallToolRequestSchema, async (request, extra) => {
    // ⬇️ 여기서 AI가 보낸 입력값을 받음!
    // request.params.arguments = { name: "John" } 같은 형태
    
    const tool = this._registeredTools[request.params.name];
    
    // 입력값 검증
    const args = await this.validateToolInput(
        tool, 
        request.params.arguments,  // ← AI가 입력한 값
        request.params.name
    );
    
    // 툴 핸들러 실행
    const result = await this.executeToolHandler(tool, args, extra);
    
    return result; // ← 이게 반환됨
});
```

### 2. 입력값을 처리하는 곳 (당신이 작성한 코드)

```typescript
// examples/server/src/simpleStreamableHttp.ts:90
server.registerTool(
    'multi-greet',
    { 
        description: 'A tool that sends different greetings',
        inputSchema: {
            name: z.string().describe('Name to greet')
        }
    },
    async ({ name }, extra): Promise<CallToolResult> => {
        // ⬇️ 여기가 바로 AI가 입력한 값을 받아서 처리하는 곳!
        // { name } = request.params.arguments에서 온 값
        
        // 로직 처리...
        await server.sendLoggingMessage({
            level: 'info',
            data: `Greeting ${name}`
        }, extra.sessionId);
        
        // ⬇️ 여기서 결과를 반환! 이게 AI에게 돌아감
        return {
            content: [
                {
                    type: 'text',
                    text: `Good morning, ${name}!`  // ← 이게 AI에게 전달됨
                }
            ]
        };
    }
);
```

### 3. 반환값이 AI에게 전달되는 곳

```typescript
// packages/server/src/server/mcp.ts:354
// executeToolHandler 내부에서
return await Promise.resolve(typedHandler(args as any, extra));
//                      ↑ 여기서 당신의 툴 핸들러가 실행되고
//                        반환값이 그대로 result로 전달됨

// 그 다음 (mcp.ts:225)
return result; // ← Server의 setRequestHandler가 이 값을 받음

// Server 클래스 내부 (server.ts:269)
const result = await Promise.resolve(handler(request, extra));
// ⬇️ 이 result가 JSON-RPC 응답으로 변환되어
// ⬇️ transport.send()를 통해 클라이언트(AI)에게 전송됨
```

## 🔑 핵심 포인트

1. **입력값 받는 곳**: `request.params.arguments` (SDK 내부: mcp.ts:215)
2. **처리하는 곳**: 등록한 툴 핸들러의 콜백 함수 (당신의 코드: simpleStreamableHttp.ts:90)
3. **반환하는 곳**: `return { content: [...] }` (당신의 코드)
4. **AI에게 전달**: `transport.send()`가 자동 처리 (SDK 내부)

**즉, `registerTool`의 세 번째 인자(콜백)에서 입력값을 받고, `return`으로 결과를 반환하면 SDK가 자동으로 AI에게 전달합니다!**

## 📝 예제 코드 구조

```typescript
// examples/server/src/myServer.ts

import { McpServer, StreamableHTTPServerTransport, createMcpExpressApp } from '@modelcontextprotocol/server';
import * as z from 'zod/v4';

// 1. 서버 생성 함수
const getServer = () => {
    const server = new McpServer({
        name: 'my-server',
        version: '1.0.0'
    });
    
    // 2. 툴 등록
    server.registerTool(
        'my-tool',
        {
            title: 'My Tool',
            description: 'Tool description',
            inputSchema: {
                param1: z.string().describe('Parameter description')
            }
        },
        async ({ param1 }, extra): Promise<CallToolResult> => {
            // 3. 여기서 입력값 처리하고 결과 반환
            return {
                content: [
                    {
                        type: 'text',
                        text: `Result: ${param1}`
                    }
                ]
            };
        }
    );
    
    return server;
};

// 4. Express 서버 설정 (simpleStreamableHttp.ts 참고)
const app = createMcpExpressApp();
// ... Transport 설정 및 라우트 설정
```

## 🔗 연결 구조 정리

### Transport vs McpServer 역할

- **Transport (`StreamableHTTPServerTransport`)**: 
  - HTTP 요청/응답 전달만 담당 (파이프 역할)
  - 메시지 파싱 및 직렬화
  - SSE 스트림 관리

- **McpServer**: 
  - 툴 등록 및 실행
  - 비즈니스 로직 처리
  - 입력값 검증 및 출력값 검증

### 데이터 흐름

```
HTTP 요청 → Transport → McpServer → 툴 핸들러 → 결과 → Transport → HTTP 응답
```

## 📚 참고 자료

- 예제 코드: `examples/server/src/simpleStreamableHttp.ts`
- SDK 문서: `packages/server/src/` (읽기만)
- API 레퍼런스: `@modelcontextprotocol/server` 패키지

