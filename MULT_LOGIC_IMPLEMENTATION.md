# MULT Logic Implementation

## Overview
Added a second "MULT Logic" to the warehouse dashboard alongside the existing MOP logic. Users can now toggle between MOP and MULT logic views using buttons in the header.

## MULT Logic Configuration

### 1. Сборка MULT (MULT Assembly/Picking)
- **Operations**: `пикинг зона хранения multi` (picking from MULTI storage zone)
- **Metric**: `operationCount` (Number of operations)
- **Norm**: 100 operations
- **Unit**: операций (operations)

### 2. Приёмка MULT (MULT Receiving)
- **Operations**: `приемка` (receipt)
- **Metric**: `qtyPieces` (Quantity in pieces)
- **Norm**: 4000 pieces
- **Unit**: шт (pieces)

### 3. Размещения MULT (MULT Placement)
- **Operations**: 
  - `перемещения` (movements)
  - `ручные перемещения` (manual movements)
  - `привязка к местам` (binding to locations)
  - `раскладка на полки` (shelf layout)
- **Metric**: `operationCount` (Number of operations)
- **Norm**: 200 operations
- **Unit**: операций (operations)

### 4. Контроль MULT (MULT Control)
- **Operations**: `контроль` (control)
- **Metric**: `operationCount` (Number of operations)
- **Norm**: 100 operations
- **Unit**: операций (operations)

## Features Implemented

1. **Toggle Buttons**: Added MOP/MULT logic toggle buttons in the dashboard header
2. **Dual Logic System**: Restructured NORMS and CHARTS_CONFIG to support both logics
3. **Data Caching**: Implemented data caching for fast logic switching without reloading Excel
4. **Dynamic Updates**: Title and indicator update based on selected logic
5. **Same Layout**: Both logics use the same 2x2 grid layout as requested

## Technical Changes

### Modified Functions:
- `extractMetrics(processedData, logic)` - Now accepts logic parameter
- `updateDashboard(forceReload)` - Added caching with force reload option
- `updateLastUpdateTime()` - Dynamic logic indicator
- `switchLogic(logic)` - New function to toggle between logics

### New Global Variables:
- `currentLogic` - Tracks active logic ('mop' or 'mult')
- `cachedProcessedData` - Stores processed Excel data for fast switching

### CSS Updates:
- `.logic-mop` - Green indicator for MOP logic
- `.logic-mult` - Orange indicator for MULT logic
- `.toggle-btn` - Styled toggle buttons with hover effects
- `.logic-toggle` - Container for toggle buttons

## Usage

1. Dashboard loads with MOP logic by default
2. Click "MULT Логика" button to switch to MULT view
3. Click "MOP Логика" button to switch back to MOP view
4. Data is cached, so switching is instant
5. Charts automatically update with the selected logic's operations and norms

## Data Sources

Both logics read from the same Excel columns as specified:
- Производственный ресурс (Production Resource)
- Дата операций (Operation Date)
- Название операции (Operation Name)
- Количество операций (Operation Count)
- Кол-во, шт (Quantity, pieces)
- And other standard columns...

The difference is in which operations are included in each chart and which metric is used for aggregation.
