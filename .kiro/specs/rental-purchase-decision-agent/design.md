# 設計書

## 概要

賃貸vs購入意思決定AIエージェントシステムは、3つの専門エージェント（賃貸推奨、購入推奨、意思決定）が協調してユーザーの住宅選択をサポートするマルチエージェントシステムです。strands-agentsフレームワークを使用してエージェント間の通信と協調を管理し、AWS Bedrock（Claude 3 Sonnet）でLLM推論を実行し、Streamlitで直感的なWebUIを提供します。

## アーキテクチャ

### システム全体構成

```mermaid
graph TB
    subgraph "Streamlit UI Layer"
        UI[Streamlit Web Interface]
        Forms[Input Forms]
        Display[Results Display]
        Chart[Radar Chart]
    end
    
    subgraph "Agent Layer"
        DecisionAgent[Decision Agent<br/>オーケストレーター]
        RentalTool[Rental Agent Tool]
        PurchaseTool[Purchase Agent Tool]
    end
    
    subgraph "LLM Layer"
        Bedrock[AWS Bedrock]
        Claude[Claude 4 Sonnet]
    end
    
    subgraph "Data Layer"
        UserData[User Input Data]
        AgentResults[Agent Analysis Results<br/>保存用]
        ChartData[Chart Data]
    end
    
    UI --> Forms
    Forms --> UserData
    UserData --> DecisionAgent
    DecisionAgent --> RentalTool
    DecisionAgent --> PurchaseTool
    RentalTool --> Bedrock
    PurchaseTool --> Bedrock
    Bedrock --> Claude
    DecisionAgent --> Bedrock
    DecisionAgent --> AgentResults
    DecisionAgent --> ChartData
    ChartData --> Chart
    AgentResults --> Display
    Chart --> UI
    Display --> UI
```

### エージェント協調フロー

```mermaid
sequenceDiagram
    participant UI as Streamlit UI
    participant DA as Decision Agent
    participant RT as Rental Tool
    participant PT as Purchase Tool
    participant LLM as AWS Bedrock
    
    UI->>DA: ユーザー入力データ
    
    Note over DA: DecisionAgentがオーケストレーション開始
    DA->>RT: 賃貸分析ツール呼び出し
    RT->>LLM: 賃貸推奨プロンプト
    LLM->>RT: 賃貸分析結果
    RT->>DA: 賃貸エージェント主張
    
    DA->>PT: 購入分析ツール呼び出し
    PT->>LLM: 購入推奨プロンプト
    LLM->>PT: 購入分析結果
    PT->>DA: 購入エージェント主張
    
    Note over DA: 両方の主張を受け取り意思決定
    DA->>LLM: 意思決定プロンプト<br/>(賃貸・購入主張含む)
    LLM->>DA: 最終推奨・理由・スコア
    DA->>UI: 全結果（推奨・理由・チャート）
```

## コンポーネントと インターフェース

### 1. Streamlit UIコンポーネント

#### 入力フォームコンポーネント
```python
class InputForm:
    def render_required_fields(self) -> Dict[str, Any]:
        """必須項目の入力フォームをレンダリング"""
        pass
    
    def render_optional_fields(self) -> Dict[str, Any]:
        """任意項目の入力フォームをレンダリング"""
        pass
    
    def validate_input(self, data: Dict[str, Any]) -> bool:
        """入力データの検証"""
        pass
```

#### 結果表示コンポーネント
```python
class ResultsDisplay:
    def display_agent_arguments(self, rental_result: str, purchase_result: str):
        """各エージェントの論拠を表示"""
        pass
    
    def display_final_recommendation(self, decision: str, reasoning: str):
        """最終推奨と理由を表示"""
        pass
    
    def display_radar_chart(self, scores: Dict[str, float]):
        """6軸レーダーチャートを表示"""
        pass
```

### 2. エージェントコンポーネント

#### 意思決定エージェント（オーケストレーター兼用）
```python
from strands_agents import Agent, Tool

class DecisionAgent(Agent):
    def __init__(self, bedrock_client):
        super().__init__("decision_agent")
        self.bedrock_client = bedrock_client
        self.rental_tool = RentalAnalysisTool(bedrock_client)
        self.purchase_tool = PurchaseAnalysisTool(bedrock_client)
        self.tools = [self.rental_tool, self.purchase_tool]
    
    async def process_user_request(self, user_data: Dict[str, Any]) -> Dict[str, Any]:
        """ユーザーリクエストを処理して最終結果を返す"""
        # 1. 賃貸分析ツールを呼び出し
        rental_analysis = await self.rental_tool.analyze(user_data)
        
        # 2. 購入分析ツールを呼び出し  
        purchase_analysis = await self.purchase_tool.analyze(user_data)
        
        # 3. 両方の分析結果を基に最終決定
        final_decision = await self.make_final_decision(
            rental_analysis, purchase_analysis, user_data
        )
        
        return final_decision
    
    async def make_final_decision(self, rental_analysis: str, purchase_analysis: str, 
                                user_data: Dict[str, Any]) -> Dict[str, Any]:
        """最終的な意思決定を行う"""
        pass
    
    def calculate_radar_scores(self, analysis_result: str) -> Dict[str, float]:
        """6軸レーダーチャート用のスコア計算"""
        pass
```

#### 賃貸分析ツール
```python
class RentalAnalysisTool(Tool):
    def __init__(self, bedrock_client):
        super().__init__(
            name="rental_analysis",
            description="賃貸住宅のメリット・デメリットを分析するツール"
        )
        self.bedrock_client = bedrock_client
    
    async def analyze(self, user_data: Dict[str, Any]) -> str:
        """賃貸のメリット・デメリット分析"""
        prompt = self.create_rental_prompt(user_data)
        return await self.bedrock_client.invoke_model(prompt)
    
    def create_rental_prompt(self, user_data: Dict[str, Any]) -> str:
        """賃貸を推奨する観点でのプロンプト作成"""
        pass
```

#### 購入分析ツール
```python
class PurchaseAnalysisTool(Tool):
    def __init__(self, bedrock_client):
        super().__init__(
            name="purchase_analysis", 
            description="住宅購入のメリット・デメリットを分析するツール"
        )
        self.bedrock_client = bedrock_client
    
    async def analyze(self, user_data: Dict[str, Any]) -> str:
        """購入のメリット・デメリット分析"""
        prompt = self.create_purchase_prompt(user_data)
        return await self.bedrock_client.invoke_model(prompt)
    
    def create_purchase_prompt(self, user_data: Dict[str, Any]) -> str:
        """購入を推奨する観点でのプロンプト作成"""
        pass
```

### 3. AWS Bedrock統合コンポーネント

```python
class BedrockLLMClient:
    def __init__(self, region_name: str = "us-east-1"):
        self.client = boto3.client('bedrock-runtime', region_name=region_name)
        self.model_id = "anthropic.claude-4-sonnet-20241022-v1:0"
    
    async def invoke_model(self, prompt: str, max_tokens: int = 4000) -> str:
        """Claude 4 Sonnetモデルを呼び出し"""
        pass
    
    def format_prompt_for_claude(self, system_prompt: str, user_prompt: str) -> str:
        """Claude用のプロンプト形式に変換"""
        pass
```

## データモデル

### ユーザー入力データモデル
```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class UserInput:
    # 必須項目
    family_composition: str  # 家族構成
    age: int  # 年齢
    gender: str  # 性別
    annual_income: int  # 年収
    current_housing: str  # 現在の住居形態
    desired_area: str  # 希望エリア
    
    # 任意項目
    future_plans: Optional[str] = None  # 将来設計
    lifestyle: Optional[str] = None  # 趣味・ライフスタイル
```

### エージェント分析結果モデル
```python
@dataclass
class AgentAnalysis:
    agent_name: str
    recommendation: str  # "rental" or "purchase"
    arguments: str  # 論拠
    merits: List[str]  # メリット
    demerits: List[str]  # デメリット
```

### 最終決定結果モデル
```python
@dataclass
class FinalDecision:
    recommendation: str  # "rental" or "purchase"
    reasoning: str  # 決定理由
    confidence_score: float  # 信頼度
    radar_scores: Dict[str, float]  # 6軸スコア
    
    # 6軸の定義
    RADAR_AXES = {
        "economic": "経済性",
        "flexibility": "柔軟性", 
        "asset_formation": "資産形成",
        "safety": "安全性",
        "comfort": "快適性",
        "future_adaptability": "将来性"
    }
```

## エラーハンドリング

### エラー分類と対応

1. **入力検証エラー**
   - 必須項目未入力
   - 数値項目の形式エラー
   - 対応：フロントエンドでの即座なフィードバック

2. **AWS Bedrockエラー**
   - API呼び出し失敗
   - レート制限
   - 対応：リトライ機構とフォールバック

3. **エージェント処理エラー**
   - LLM応答の解析失敗
   - タイムアウト
   - 対応：エラーログ記録と代替処理

```python
class ErrorHandler:
    @staticmethod
    def handle_bedrock_error(error: Exception) -> str:
        """Bedrockエラーの処理"""
        pass
    
    @staticmethod
    def handle_agent_error(agent_name: str, error: Exception) -> str:
        """エージェントエラーの処理"""
        pass
    
    @staticmethod
    def handle_validation_error(field: str, value: Any) -> str:
        """入力検証エラーの処理"""
        pass
```

## テスト戦略

### 1. 単体テスト
- 各エージェントクラスの個別テスト
- データモデルの検証テスト
- AWS Bedrock統合のモックテスト

### 2. 統合テスト
- エージェント間の協調動作テスト
- エンドツーエンドのワークフローテスト
- UI統合テスト

### 3. パフォーマンステスト
- 並列エージェント処理の性能測定
- AWS Bedrock API呼び出しの応答時間測定
- Streamlitアプリケーションの応答性テスト

```python
# テスト例
class TestRentalAnalysisTool:
    def test_create_rental_prompt(self):
        """賃貸プロンプト作成のテスト"""
        pass
    
    def test_analyze(self):
        """賃貸分析のテスト"""
        pass

class TestPurchaseAnalysisTool:
    def test_create_purchase_prompt(self):
        """購入プロンプト作成のテスト"""
        pass
    
    def test_analyze(self):
        """購入分析のテスト"""
        pass

class TestDecisionAgent:
    def test_process_user_request(self):
        """ユーザーリクエスト処理のテスト"""
        pass
    
    def test_tool_integration(self):
        """ツール統合のテスト"""
        pass
    
    def test_final_decision_making(self):
        """最終意思決定のテスト"""
        pass
```

### テストデータ
```python
SAMPLE_USER_DATA = {
    "family_composition": "夫婦+子供2人",
    "age": 35,
    "gender": "男性",
    "annual_income": 6000000,
    "current_housing": "賃貸マンション",
    "desired_area": "東京都世田谷区",
    "future_plans": "子供の進学を考慮",
    "lifestyle": "在宅勤務中心"
}
```