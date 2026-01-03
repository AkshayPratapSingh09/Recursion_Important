# Recursion_Important

## 1. Print all the Subsequences

### Steps to Solve using Recursion ("Pick and Don't Pick" Pattern)

1.  **Define parameters:** The recursive function needs track of the **current index** being processed in the input array, a **temporary data structure** (like an ArrayList) to build the current subsequence, and a **final resultant list** to store completed subsequences.
2.  **Base Case Condition:** Check if the **current index** has reached the end of the array (i.e., `index == arr.length`).
    * If true, it means a subsequence has been completely formed. Create a **deep copy** of the temporary structure, add it to the final resultant list, and **return**.
3.  **"Pick" Logic:**
    * Add the array element at the current index to the temporary data structure.
    * Make a **recursive call** for the next index (`index + 1`).
4.  **Backtracking Step:**
    * When control returns from the "Pick" recursive call, **remove** the element that was just added to the temporary structure. This is crucial to restore the state before exploring the "don't pick" path.
5.  **"Don't Pick" Logic:**
    * Make another **recursive call** for the next index (`index + 1`) *without* having the current element in the temporary structure.
```mermaid
graph TD
    %% ================= Styling Definitions =================
    %% Green style for base cases (leaf nodes) where results are added
    classDef baseCase fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724,rx:5,ry:5;
    %% Grey style for intermediate recursive calls
    classDef intermediate fill:#e9ecef,stroke:#6c757d,stroke-width:1px,rx:5,ry:5;
    %% Yellow style for the initial problem context box
    classDef infoBox fill:#fff3cd,stroke:#ffeeba,stroke-width:3px,color:#856404,rx:10,ry:10,font-size:14px;

    %% Define standard link style
    linkStyle default stroke-width:2px,fill:none,stroke:black;

    %% ================= Question Context Box =================
    %% This subgraph creates a separate visual container for the initial state
    subgraph Context [Initial Problem Context]
        %% A single node inside the subgraph to hold text
        ProblemInfo["<b>Input Array:</b> arr = { 9, 5, 7 }<br/><b>Indices:</b> 0, 1, 2<br/><b>Goal:</b> Find all subsequences using recursion"]:::infoBox
    end

    %% ================= The Recursion Tree =================

    %% --- Level 0: Root Call ---
    Root["<b>START</b><br/>solve(idx:0, curr:[])"]:::intermediate

    %% --- Level 1: Processing index 0 (Value: 9) ---
    %% Left Branch: Pick 9
    Root -- "Pick 9 ⤵" --> L1_Pick["solve(idx:1, curr:[9])"]:::intermediate
    %% Right Branch: Don't Pick 9 (after backtracking)
    Root -- "No Pick ⮡" --> L1_NoPick["solve(idx:1, curr:[])"]:::intermediate

    %% --- Level 2: Processing index 1 (Value: 5) ---
    
    %% From Left Branch (curr:[9])
    L1_Pick -- "Pick 5 ⤵" --> L2_P_P["solve(idx:2, curr:[9, 5])"]:::intermediate
    L1_Pick -- "No Pick ⮡" --> L2_P_NP["solve(idx:2, curr:[9])"]:::intermediate

    %% From Right Branch (curr:[])
    L1_NoPick -- "Pick 5 ⤵" --> L2_NP_P["solve(idx:2, curr:[5])"]:::intermediate
    L1_NoPick -- "No Pick ⮡" --> L2_NP_NP["solve(idx:2, curr:[])"]:::intermediate

    %% --- Level 3: Processing index 2 (Value: 7) -> Leading to Base Cases ---

    %% Branch originating from [9,5]
    L2_P_P -- "Pick 7 ⤵" --> BC1("<b>BASE CASE (idx=3)</b><br/>Add to ans: <b>[9, 5, 7]</b>"):::baseCase
    L2_P_P -- "No Pick ⮡" --> BC2("<b>BASE CASE (idx=3)</b><br/>Add to ans: <b>[9, 5]</b>"):::baseCase

    %% Branch originating from [9]
    L2_P_NP -- "Pick 7 ⤵" --> BC3("<b>BASE CASE (idx=3)</b><br/>Add to ans: <b>[9, 7]</b>"):::baseCase
    L2_P_NP -- "No Pick ⮡" --> BC4("<b>BASE CASE (idx=3)</b><br/>Add to ans: <b>[9]</b>"):::baseCase

    %% Branch originating from [5]
    L2_NP_P -- "Pick 7 ⤵" --> BC5("<b>BASE CASE (idx=3)</b><br/>Add to ans: <b>[5, 7]</b>"):::baseCase
    L2_NP_P -- "No Pick ⮡" --> BC6("<b>BASE CASE (idx=3)</b><br/>Add to ans: <b>[5]</b>"):::baseCase

    %% Branch originating from []
    L2_NP_NP -- "Pick 7 ⤵" --> BC7("<b>BASE CASE (idx=3)</b><br/>Add to ans: <b>[7]</b>"):::baseCase
    L2_NP_NP -- "No Pick ⮡" --> BC8("<b>BASE CASE (idx=3)</b><br/>Add to ans: <b>[]</b>"):::baseCase
```

## Approach to Solve

```

//int[] arr = { 9, 5, 7 };
        ArrayList<ArrayList<Integer>> ans = new ArrayList<>();
        ArrayList<Integer> current = new ArrayList<>();
        solve(0, current, arr, ans);
        System.out.println(ans);

public static void solve(int index, ArrayList<Integer> current, int[] arr, ArrayList<ArrayList<Integer>> ans) {

        if (index >= arr.length) {
            // Add a deep copy of the current subsequence to the answer list
            ans.add(new ArrayList<>(current));
            return;
        }

        // Pick Condition
        current.add(arr[index]);
        solve(index + 1, current, arr, ans);

        // NoPick Condition
        current.remove(current.size() - 1);
        solve(index + 1, current, arr, ans);
    }
```

Output :
```
Input Array --> [9, 5, 7]
Output Array --> [[9, 5, 7], [9, 5], [9, 7], [9], [5, 7], [5], [7], []]
```

## 2. Find all Subsequences with Sum = k


```mermaid
graph TD
    %% ================= Styling Definitions =================
    %% Green style for SUCCESS base cases (sum == target)
    classDef success fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724,rx:5,ry:5;
    %% Red dashed style for PRUNED branches (sum > target)
    classDef pruned fill:#f8d7da,stroke:#dc3545,stroke-width:1px,color:#721c24,rx:5,ry:5,stroke-dasharray: 5 5;
    %% Grey/Orange dashed style for reaching end of array without success
    classDef endFail fill:#fff3cd,stroke:#ffc107,stroke-width:1px,color:#856404,rx:5,ry:5,stroke-dasharray: 5 5;
    %% Standard Grey style for intermediate recursive calls
    classDef intermediate fill:#e9ecef,stroke:#6c757d,stroke-width:1px,rx:5,ry:5,font-size:13px;
    
    %% Context Box Style
    classDef infoBox fill:#e2e3e5,stroke:#383d41,stroke-width:2px,color:#383d41,rx:10,ry:10,font-size:14px;

    %% Standard link style
    linkStyle default stroke-width:2px,fill:none,stroke:black;

    %% ================= Question Context Box =================
    subgraph Context [Problem Context]
        ProblemInfo["<b>Input:</b> arr = { 5, 9, 4 }, target = 9<br/><b>Indices:</b> 0, 1, 2<br/><b>Condition:</b> Stop branch if total > target"]:::infoBox
    end

    %% ================= The Recursion Tree =================

    %% --- Level 0: Root Call ---
    Root["<b>START</b><br/>idx:0, tot:0, curr:[]"]:::intermediate

    %% --- Level 1: Processing index 0 (Value: 5) ---
    %% Pick 5
    Root -- "+5 (Pick) ⤵" --> L1_Pick["idx:1, tot:5, curr:[5]"]:::intermediate
    %% Don't Pick
    Root -- "(No Pick) ⮡" --> L1_NoPick["idx:1, tot:0, curr:[]"]:::intermediate

    %% --- Level 2: Processing index 1 (Value: 9) ---
    
    %% From [5] path
    L1_Pick -- "+9 (Pick) ⤵" --> L2_PP["idx:2, tot:14, curr:[5,9]"]:::intermediate
    %% PRUNING HAPPENS HERE: 14 > 9
    L2_PP -.-> Prune1["<b>PRUNED</b><br/>(14 > 9)"]:::pruned
    
    L1_Pick -- "(No Pick) ⮡" --> L2_PNP["idx:2, tot:5, curr:[5]"]:::intermediate

    %% From [] path
    L1_NoPick -- "+9 (Pick) ⤵" --> L2_NPP["idx:2, tot:9, curr:[9]"]:::intermediate
    %% SUCCESS HAPPENS HERE: 9 == 9
    L2_NPP --> Success1["<b>SUCCESS!</b><br/>tot==9. Add <b>[9]</b>"]:::success
    
    L1_NoPick -- "(No Pick) ⮡" --> L2_NPNP["idx:2, tot:0, curr:[]"]:::intermediate


    %% --- Level 3: Processing index 2 (Value: 4) ---

    %% From [5] path (tot:5)
    L2_PNP -- "+4 (Pick) ⤵" --> L3_PNPP["idx:3, tot:9, curr:[5,4]"]:::intermediate
    %% SUCCESS HAPPENS HERE: 9 == 9
    L3_PNPP --> Success2["<b>SUCCESS!</b><br/>tot==9. Add <b>[5,4]</b>"]:::success

    L2_PNP -- "(No Pick) ⮡" --> L3_PNPNP["idx:3, tot:5, curr:[5]"]:::intermediate
    L3_PNPNP -.-> Fail1["End of Array (tot!=9)"]:::endFail

    %% From [] path (tot:0)
    L2_NPNP -- "+4 (Pick) ⤵" --> L3_NPNPP["idx:3, tot:4, curr:[4]"]:::intermediate
    L3_NPNPP -.-> Fail2["End of Array (tot!=9)"]:::endFail

    L2_NPNP -- "(No Pick) ⮡" --> L3_NPNPNP["idx:3, tot:0, curr:[]"]:::intermediate
    L3_NPNPNP -.-> Fail3["End of Array (tot!=9)"]:::endFail
```
```
public static void solve(int[] arr, int index, int total, int target, ArrayList<ArrayList<Integer>> ans, ArrayList<Integer> curr){

        // base Case
        if(total > target) return;
        if(total == target) {
            ans.add(new ArrayList<>(curr));
            return;   
        };
        if (index >= arr.length){
            return;
        }
        //Pick Logic      
        curr.add(arr[index]);
        int sum = total + arr[index];
        solve(arr, index+1, sum, target, ans, curr);

        //NoPick Logic
        sum -= curr.remove(curr.size()-1);
        solve(arr, index+1, sum, target, ans, curr);
    }
```
Output:
```
Input Array => [5,9,4]
Output Array => [[5, 4], [9]]
```

## 3. Check If there exists a Subsequence with Sum = k
- With Simple Variations we can solve this
  ```
  ArrayList<Integer> curr = new ArrayList<>();

        System.out.println(solve(arr, 0, 0, k, curr ));
        
    }

     public static boolean solve(int[] arr, int index, int total, int target, ArrayList<Integer> curr){


        // base Case
        if(total > target) return false;
        if(total == target) {
            System.out.println(curr);
            // ans.add(new ArrayList<>(curr));
            return true;   
        };
        if (index >= arr.length){
            return false;
        }

        //Pick Logic
        curr.add(arr[index]);
        int sum = total + arr[index];
        if(solve(arr, index+1, sum, target, curr)){
            return true;
        }
        
        //No Pick Logic
        sum -= curr.remove(curr.size()-1);
        if(solve(arr, index+1, sum, target, curr)){
            return true;
        }

        return false;

    }
  ```
## 4. Count all Subsequences with Sum = k
