# Query Builder

## SELECT

```php
// SELECT * FROM mytable LIMIT 20, 10
$query = $this->db->get('mytable', 10, 20);
```

```php
$query = $this->db->get_where('mytable', array('id' => $id), $limit, $offset);
```

```php
$this->db->select('title, content, date');
$query = $this->db->get('mytable');
```

```php
$this->db->select('title, content, date');
$this->db->from('mytable');
$this->db->order_by('cnt', 'DESC');
$this->db->limit(100);
$query = $this->db->get();
```

```php
echo $query->num_rows();
```

## WHERE

```php
$this->db->where('modified_at <', date());
```

```php
$array = [
  'name !=' => $name,
  'id <' => $id,
  'date >' => $date
];
$this->db->where($array);
```

## INSERT

```php
$str = $this->db->insert_string('mytable', [
  'field1' => 'value1',
  'field2' => 'value2',
]);
echo $str, "\n\n";
```

```php
$str = $this->db->insert('mytable', [
  'field1' => 'value1',
  'field2' => 'value2',
]);
```
- UPDATE

```php
$this->db->set('field', 'field+1', FALSE);
$this->db->where('id', 2);
$this->db->update('mytable');
```

```php
$data = array(
        'title' => $title,
        'name' => $name,
);
$this->db->where('id', $id);
$this->db->update('mytable', $data);
```

## Transaction

```php
$this->db->trans_start();
# ...
$this->db->trans_complete();
```