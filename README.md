# YOLO-Based Human Tracking and Crowd State Analysis System


A video analytics system that detects, tracks humans, and classifies crowd behavior into interpretable states such as organized flow, chaotic rush, or congested crowd. Built with YOLO11 for real-time performance.

##  Features

- **Multi-class object detection** with user-specified classes
- **Persistent tracking** across frames with ID assignment
- **Crowd-state analysis** based on count, compactness, flow coherence, and motion
- **Scene classification**: sparse movement, organized flow, dense crowd, chaotic rush
- **Hazardous status** overlay on output video
- **Annotated video output** with boxes, trajectories, metrics
- **ROI support** for zone-specific analysis
- **Configurable thresholds** for scene interpretation

## Architecture

```
Input Video → YOLO11 Detection → Tracking → Motion Analysis → Crowd Classification → Annotated Output Video
```

The pipeline separates:
1. **Detection layer** (YOLO boxes)
2. **Tracking layer** (persistent IDs + centroid histories)
3. **Analysis layer** (count, compactness, coherence, stagnation)
4. **Classification layer** (scene state + hazardous flag)
5. **Visualization layer** (overlays + output video)

## 📊 Key Metrics

| Metric | Purpose | Computation |
|--------|---------|-------------|
| Person Count | Scene load | Active tracked persons |
| Compactness | Packing density | Inverse nearest-neighbor distance |
| Flow Coherence | Direction agreement | Average direction vector magnitude |
| Low-Motion Ratio | Stagnation | Fraction below speed threshold |
| Crowd State | Scene interpretation | Rule-based classification |
| Hazardous Flag | Risk indicator | Threshold-based binary |

##  Quick Start

```bash
# Clone repository
git clone https://github.com/yourusername/yolo-crowd-analysis.git
cd yolo-crowd-analysis

# Install dependencies
pip install -r requirements.txt

# Run analysis
python main.py --input input.mp4 --output output.mp4
```

##  Usage

### Basic tracking
```python
python main.py \
  --input campus.mp4 \
  --output campus_analyzed.mp4 \
  --classes person
```

### ROI analysis
```python
python main.py \
  --input corridor.mp4 \
  --output corridor_roi.mp4 \
  --roi "[[100,100],[900,100],[900,600],[100,600]]" \
  --classes person
```

### Custom thresholds
```python
python main.py \
  --input event.mp4 \
  --output event_custom.mp4 \
  --low-speed 8.0 \
  --high-compact 0.25
```

##  Example Outputs

### Organized Flow (Safe)
```
Count: 28
Scene: Organized flow  
Status: SAFE
Compactness: 0.18
Flow coherence: 0.82
Low-motion ratio: 0.21
```

### Chaotic Rush (Hazardous)
```
Count: 34
Scene: Chaotic rush
Status: HAZARDOUS
Compactness: 0.42
Flow coherence
