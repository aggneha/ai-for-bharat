# Design Document: VisualEIA

## Overview

VisualEIA is a Python-based application that processes EIA PDF documents using an LLM-orchestrated pipeline with Model Context Protocol (MCP):

1. **PDF Extraction**: Extract raw text from PDF documents
2. **LLM Orchestration**: Claude or compatible LLM with MCP support that:
   - Extracts structured environmental data from PDF text
   - Analyzes data and generates mitigation suggestions
   - Controls Blender through MCP server to create 3D visualizations
3. **Video Rendering**: Blender renders the scene to an MP4 video

The system is designed as a simple web interface where users upload a PDF and receive a visualization video plus mitigation suggestions.

## Architecture

```mermaid
graph LR
    A[User] -->|Upload PDF| B[Web Interface]
    B --> C[PDF Extractor]
    C -->|Raw Text| D[LLM with MCP]
    D -->|Extract Data| D
    D -->|Analyze & Suggest| D
    D -->|MCP Tools| E[Blender MCP Server]
    E -->|Control| F[Blender]
    F -->|Render| G[MP4 Video]
    D -->|Mitigation JSON| H[Output Formatter]
    G --> H
    H -->|Video + Report| B
    B -->|Download| A
```

### Component Responsibilities

- **Web Interface**: Simple upload/download UI (Flask or FastAPI)
- **PDF Extractor**: Extracts raw text from PDF using pdfplumber
- **LLM with MCP**: Claude or other MCP-compatible LLM that:
  - Extracts structured environmental data from PDF text
  - Analyzes data and generates mitigation suggestions
  - Uses MCP tools to control Blender for scene creation
- **Blender MCP Server**: MCP server that exposes Blender operations as tools to the LLM
- **Blender**: 3D software that creates and renders scenes based on MCP commands
- **Output Formatter**: Packages video and mitigation suggestions for delivery

### Why MCP Integration?

Using the Blender MCP server simplifies the architecture significantly:
- **No manual Blender scripting**: LLM directly controls Blender through MCP tools
- **Natural language to 3D**: LLM interprets environmental data and creates appropriate visualizations
- **Flexible visualization**: LLM can adapt visualization style based on data characteristics
- **Simplified development**: Less custom code for Blender scene generation

## Components and Interfaces

### 1. PDF Extractor

**Purpose**: Extract raw text content from PDF files

**Interface**:
```python
def extract_text_from_pdf(pdf_path: str) -> str:
    """
    Extract all text content from a PDF file.
    
    Args:
        pdf_path: Path to the PDF file
        
    Returns:
        Extracted text as a single string
        
    Raises:
        PDFExtractionError: If PDF is invalid or unreadable
    """
```

**Implementation Notes**:
- Use pdfplumber for better table extraction support
- Handle multi-column layouts by processing page by page
- Preserve structure where possible (headings, sections)

### 2. LLM Orchestrator with MCP

**Purpose**: Orchestrate the entire pipeline using an LLM with MCP support

**Data Models**:
```python
@dataclass
class ImpactData:
    air_pollution: Dict[str, float]  # e.g., {"PM2.5": 45.2, "NO2": 30.1}
    water_usage: Dict[str, float]    # e.g., {"daily_liters": 50000}
    deforestation: Dict[str, float]  # e.g., {"hectares": 12.5}
    noise_levels: Dict[str, float]   # e.g., {"decibels": 75}
    waste_generation: Dict[str, float]  # e.g., {"tons_per_day": 5.2}
    carbon_emissions: Dict[str, float]  # e.g., {"tons_co2_per_year": 1200}
    location: Optional[Dict[str, Any]]  # e.g., {"lat": 28.6139, "lon": 77.2090, "name": "Delhi"}

@dataclass
class MitigationSuggestion:
    impact_area: str  # e.g., "air_pollution", "deforestation"
    severity: str     # "high", "medium", "low"
    suggestion: str   # Detailed mitigation recommendation
    priority: int     # 1 (highest) to 5 (lowest)
```

**Interface**:
```python
def process_eia_with_llm(
    pdf_text: str,
    mcp_client: Any
) -> Tuple[ImpactData, List[MitigationSuggestion], str]:
    """
    Process EIA text using LLM with MCP to extract data, generate suggestions,
    and create Blender visualization.
    
    Args:
        pdf_text: Raw text extracted from PDF
        mcp_client: MCP client connected to Blender MCP server
        
    Returns:
        Tuple of (impact_data, mitigation_suggestions, video_path)
        
    Raises:
        ProcessingError: If any step fails
    """
```

**Implementation Notes**:
- Use Claude API with MCP support or compatible LLM
- Connect to Blender MCP server before processing
- Use a multi-step prompt that:
  1. Extracts structured environmental data from PDF text
  2. Analyzes data and generates mitigation suggestions
  3. Uses MCP tools to create Blender scene based on extracted data
  4. Triggers rendering through MCP tools
- The LLM handles all three stages in a single conversation with tool use

**Example Prompt Flow**:
```
System: You have access to Blender through MCP tools. Your task is to:
1. Extract environmental impact data from the EIA document
2. Generate mitigation suggestions
3. Create a 3D visualization in Blender showing the environmental impacts

User: [PDF text content]

LLM will use MCP tools like:
- create_scene()
- add_object(type, position, properties)
- add_material(object, color, properties)
- add_particle_system(object, settings)
- set_camera_animation(keyframes)
- render_animation(output_path, settings)
```

### 3. Blender MCP Server

**Purpose**: Expose Blender operations as MCP tools for LLM control

**Implementation Notes**:
- Use existing Blender MCP server implementation or create minimal wrapper
- Expose key Blender operations as MCP tools:
  - **Scene management**: Create/clear scenes, add objects
  - **Object creation**: Meshes, curves, particle systems
  - **Materials**: Apply colors, textures, shaders
  - **Animation**: Set keyframes, camera paths
  - **Rendering**: Configure and trigger renders
- Run Blender in background mode with MCP server listening
- Handle tool calls from LLM and execute corresponding Blender Python API commands

**Key MCP Tools**:
```python
# Example MCP tool definitions
{
  "create_scene": "Create a new Blender scene",
  "add_object": "Add a 3D object (cube, sphere, plane, etc.)",
  "add_particle_system": "Add particle system for effects",
  "set_material": "Apply material/color to object",
  "position_object": "Set object position in 3D space",
  "add_camera_keyframe": "Add camera animation keyframe",
  "render_animation": "Render scene to video file"
}
```

### 4. Web Interface

**Purpose**: Provide simple upload/download UI

**Interface**:
```python
# FastAPI endpoints
@app.post("/upload")
async def upload_pdf(file: UploadFile) -> dict:
    """Upload PDF and start processing"""
    
@app.get("/status/{job_id}")
async def get_status(job_id: str) -> dict:
    """Check processing status"""
    
@app.get("/download/{job_id}")
async def download_results(job_id: str) -> FileResponse:
    """Download video and mitigation report"""
```

**Implementation Notes**:
- Use FastAPI for async processing
- Store uploaded files temporarily
- Use background tasks for processing pipeline
- Return job ID for status polling
- Package video + JSON mitigation report as ZIP file

## Data Models

### ImpactData
```python
@dataclass
class ImpactData:
    air_pollution: Dict[str, float]
    water_usage: Dict[str, float]
    deforestation: Dict[str, float]
    noise_levels: Dict[str, float]
    waste_generation: Dict[str, float]
    carbon_emissions: Dict[str, float]
    location: Optional[Dict[str, Any]]
    
    def to_json(self) -> str:
        """Serialize to JSON string"""
        
    @classmethod
    def from_json(cls, json_str: str) -> 'ImpactData':
        """Deserialize from JSON string"""
```

### MitigationSuggestion
```python
@dataclass
class MitigationSuggestion:
    impact_area: str
    severity: str
    suggestion: str
    priority: int
    
    def to_dict(self) -> dict:
        """Convert to dictionary"""
```

### ProcessingJob
```python
@dataclass
class ProcessingJob:
    job_id: str
    status: str  # "pending", "processing", "complete", "failed"
    pdf_path: str
    video_path: Optional[str]
    mitigation_report_path: Optional[str]
    error_message: Optional[str]
    created_at: datetime
    completed_at: Optional[datetime]
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: JSON Serialization Round Trip
*For any* valid ImpactData object, serializing to JSON and then deserializing should produce an equivalent object.
**Validates: Requirements 1.3**

### Property 2: Invalid PDF Error Handling
*For any* file that is not a valid PDF format, the extraction process should return an error rather than attempting to process it.
**Validates: Requirements 1.1, 1.4**

### Property 3: Scene Generation from Impact Data
*For any* valid ImpactData object, the Blender generator should successfully create a .blend file containing a 3D scene.
**Validates: Requirements 2.1**

### Property 4: Impact-Specific Visual Elements
*For any* ImpactData with non-empty pollution, deforestation, water, or waste data, the generated Blender scene should contain corresponding visual elements (particle systems for pollution, markers for deforestation, 3D objects for water/waste).
**Validates: Requirements 2.2, 2.3, 2.4**

### Property 5: Geographic Positioning
*For any* ImpactData with location coordinates, objects in the generated scene should be positioned according to those coordinates.
**Validates: Requirements 2.5**

### Property 6: Camera Animation Presence
*For any* generated Blender scene, the scene should contain camera keyframes for animation.
**Validates: Requirements 2.6**

### Property 7: Video Rendering Success
*For any* valid .blend file, the renderer should successfully produce a video file.
**Validates: Requirements 3.1**

### Property 8: Video Format and Quality
*For any* rendered video, the file should be in MP4 format with resolution of at least 1920x1080 and be playable by standard video players.
**Validates: Requirements 3.2, 3.3**

### Property 9: Render Progress Reporting
*For any* rendering operation, the system should emit progress updates at regular intervals until completion.
**Validates: Requirements 3.5**

### Property 10: Mitigation Suggestions Generation
*For any* valid ImpactData object, the mitigation analyzer should generate a non-empty list of MitigationSuggestion objects.
**Validates: Requirements 4.2**

### Property 11: Mitigation Priority Ordering
*For any* list of mitigation suggestions returned by the analyzer, the suggestions should be sorted in ascending order by priority value (1 = highest priority).
**Validates: Requirements 4.4**

### Property 12: Complete Output Package
*For any* successfully completed processing job, the output should include both a video file and a mitigation suggestions file.
**Validates: Requirements 4.5, 5.3**

### Property 13: Job Creation on Upload
*For any* PDF file uploaded through the web interface, a ProcessingJob should be created with a unique job_id and status set to "pending".
**Validates: Requirements 5.2**

### Property 14: Error Message Propagation
*For any* processing error that occurs, the system should update the job status to "failed" and include a descriptive error message.
**Validates: Requirements 5.4**

### Property 15: Status Tracking
*For any* processing job, querying the status endpoint should return the current state of the job (pending, processing, complete, or failed).
**Validates: Requirements 5.5**

## Error Handling

### PDF Extraction Errors
- **Invalid PDF Format**: Return `PDFExtractionError` with message "Invalid PDF file format"
- **Corrupted PDF**: Return `PDFExtractionError` with message "PDF file is corrupted or unreadable"
- **Empty PDF**: Return `PDFExtractionError` with message "PDF file contains no extractable text"

### LLM/MCP Errors
- **LLM API Failure**: Retry up to 3 times with exponential backoff, then return `ProcessingError`
- **MCP Connection Failure**: Return `ProcessingError` with message "Failed to connect to Blender MCP server"
- **MCP Tool Execution Failure**: Return `ProcessingError` with Blender error details
- **Invalid JSON Response**: Return `ProcessingError` with message "Failed to parse LLM response as valid JSON"
- **Missing Required Fields**: Return `ProcessingError` with message "Extracted data missing required fields: {field_names}"

### Blender/Rendering Errors
- **Blender Not Found**: Return `RenderError` with message "Blender executable not found in system PATH"
- **Render Failure**: Return `RenderError` with Blender render log details
- **FFMPEG Not Available**: Return `RenderError` with message "FFMPEG not available for video encoding"
- **Disk Space Insufficient**: Return `RenderError` with message "Insufficient disk space for rendering"

### Web Interface Errors
- **File Too Large**: Return 413 status with message "PDF file exceeds maximum size of 100MB"
- **Invalid File Type**: Return 400 status with message "Only PDF files are accepted"
- **Job Not Found**: Return 404 status with message "Job ID not found"
- **Processing Timeout**: Mark job as failed after 30 minutes with message "Processing timeout exceeded"

