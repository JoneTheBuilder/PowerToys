# Mouse Highlighter Memory Leak Fix - Test Plan

## Overview
This test plan validates the fix for the memory leak in the Mouse Highlighter module where shapes accumulate during long drawing sessions.

## Changes Made
1. Added shape tracking with `m_shapesCount` member variable
2. Implemented `CleanupOldShapes()` method to remove old shapes when threshold is exceeded
3. Set thresholds:
   - `MAX_SHAPES_COUNT = 1000` - triggers cleanup when exceeded
   - `CLEANUP_BATCH_SIZE = 200` - number of shapes removed per cleanup

## Test Scenarios

### 1. Normal Usage Test
- Enable Mouse Highlighter
- Click and drag for 10-20 seconds
- Verify: Highlighting works normally, no visual glitches

### 2. Extended Drawing Session Test
- Enable Mouse Highlighter  
- Hold down left mouse button and move continuously for 2-3 minutes
- Expected: Memory usage should stabilize after initial growth
- Verify: No continuous memory growth, drawing remains smooth

### 3. Cleanup Trigger Test
- Enable Mouse Highlighter with debug logging
- Draw continuously until shape count exceeds 1000
- Expected: Log message "Cleaned up old shapes. Remaining count: X"
- Verify: Oldest shapes are removed, newest remain visible

### 4. Visual Continuity Test
- During cleanup, ensure no visual "jumps" or gaps in the drawing trail
- The removal of old shapes should be imperceptible to the user

### 5. Performance Test
- Monitor CPU usage during extended drawing sessions
- Should not increase significantly after cleanup kicks in

## Build Instructions
1. Build the MouseHighlighter module with the changes
2. Enable debug logging to see cleanup messages
3. Run PowerToys and enable Mouse Highlighter

## Success Criteria
- No memory leaks during extended usage
- Smooth visual experience maintained
- Cleanup is transparent to user
- Performance remains consistent