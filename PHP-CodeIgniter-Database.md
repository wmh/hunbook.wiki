## Query Builder

*
```
// SELECT * FROM mytable LIMIT 20, 10
$query = $this->db->get('mytable', 10, 20);
```

```
$query = $this->db->get_where('mytable', array('id' => $id), $limit, $offset);
```

```
$this->db->select('title, content, date');
$query = $this->db->get('mytable');
```

```
$this->db->select('title, content, date');
$this->db->from('mytable');
$this->db->order_by('cnt', 'DESC');
$this->db->limit(100);
$query = $this->db->get();
```
