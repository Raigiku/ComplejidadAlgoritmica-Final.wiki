```csharp
public class Format
{
	public int Quantity { get; set; }
	
	public string Identification { get; set; }
	
	public int Height { get; set; }
	
	public int Width  { get; set; }
	
	public int Length { get; set; }
	
	public IENum { get; set; }
	
}

public class Block
{
	public Format Format { get; set; }
	
	public Orientation Orientation { get; set; }
	
	public Vector3 Position { get; set; }
	
	public Container Container { get; set; }
	
	public Block(Format format){
		this.Format = format;
		Container = null;
	}
	
}

```