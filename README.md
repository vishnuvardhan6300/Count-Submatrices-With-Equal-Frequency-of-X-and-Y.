# Count-Submatrices-With-Equal-Frequency-of-X-and-Y.
leetcode problem No:3212

class Solution {
    public int numberOfSubmatrices(char[][] grid) {
        int n = grid.length, m = grid[0].length;

        int ans = 0;

        int[][] diff = new int[n + 1][m + 1];
        int[][] xCount = new int[n + 1][m + 1];

        // Build prefix sums
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                int val = 0, x = 0;

                if (grid[i - 1][j - 1] == 'X') {
                    val = 1;
                    x = 1;
                } else if (grid[i - 1][j - 1] == 'Y') {
                    val = -1;
                }

                diff[i][j] = val + diff[i - 1][j] + diff[i][j - 1] - diff[i - 1][j - 1];
                xCount[i][j] = x + xCount[i - 1][j] + xCount[i][j - 1] - xCount[i - 1][j - 1];
            }
        }

        // Check all rectangles from (0,0)
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {

                int sum = diff[i][j];     // X - Y
                int x = xCount[i][j];    // number of X

                if (sum == 0 && x > 0) {
                    ans++;
                }
            }
        }

        return ans;
    }
}
