# 4/16

## Biginner151

### 問C:Welcome to AtCoder

* 問題: https://atcoder.jp/contests/abc151/tasks/abc151_c

* コード: https://github.com/showma0734/atcoder_beginner151/blob/master/C.rb

```
def valid?(n, m, p_arr, s_arr)
  return false unless [n, m].all?{|obj| obj.is_a?(Integer)}
  return false unless [p_arr, s_arr].all?{|obj| obj.is_a?(Array)}
  return false unless p_arr.all?{|obj| obj.is_a?(Integer)}
  return false if n < 1 || n > 10**5
  return false if m < 0 || m > 10**5
  return false if p_arr.any?{|p| p < 1 || p > n }
  return false unless s_arr.all?{|s| s == "AC" || s == "WA"}
  return false if m != p_arr.size
  return false if m != s_arr.size
  true
end

def welcome(n, m, p_arr, s_arr)
  return nil unless valid?(n, m, p_arr, s_arr)
  sum = p_arr.zip(s_arr).uniq.select{|arr| arr[1] == "AC"}.size
  if sum == 0
    penalty = 0
  else
    arr = p_arr.zip(s_arr).uniq
    ac_idx = arr.map.with_index(1){|s, idx|idx if s[1] == "AC"}.compact
    penalty = ac_idx.max - sum
  end
  "#{sum} #{penalty}"
end
```

*zipメソッドでp_arrとS_arrの同じインデックスの要素で配列にし、重複を消し、"AC"のものの数をだし、正解数sumを出した。with_indexで"AC"の物だけのインデックスの配列を作り、compactでnilを消した。

## Beginner 152

### 問A

* 問題: https://atcoder.jp/contests/abc152/tasks/abc152_a

* コード: https://github.com/showma0734/atcoder_beginner152/blob/master/A.rb

### 問B
* 問題: https://atcoder.jp/contests/abc152/tasks/abc152_b

* コード: https://github.com/showma0734/atcoder_beginner152/blob/master/B.rb

```
def valid?(a, b)
  return false unless [a, b].all?{|obj| obj.is_a?(Integer)}
  return false if a < 1 || a > 9
  return false if b < 1 || b > 9
  true
end

def comparing(a, b)
  return nil unless valid?(a, b)
  a_s = a.to_s*b
  b_s = b.to_s*a
  [a_s, b_s].sort.shift
end

```


### 問C
* 問題: https://atcoder.jp/contests/abc152/tasks/abc152_c

* コード: https://github.com/showma0734/atcoder_beginner152/blob/master/C.rb

```
def valid?(n, p_arr)
  return false unless n.is_a?(Integer)
  return false unless p_arr.is_a?(Array)
  return false unless p_arr.all?{|obj| obj.is_a?(Integer)}
  return false if n < 1 || n > 10**5
  return false if n != p_arr.size
  return false if p_arr.sort != (1..n).to_a
  true
end

def elements(n, p_arr)
  return nil unless valid?(n, p_arr)
  count = 0
  min = p_arr[0]
  (0..n - 1).each do |num|
    if p_arr[num] <= min
      min = p_arr[num]
      count += 1
    end
  end
  count
end

```

* p_arr[0]をminに入れ、eachループでp_arr[num]のときmin以下だったら、minにp_arr[num]を入れ、ぐるぐる回し、count+=1 していき、p_arr[num] がminを超えたら止まるという処理。